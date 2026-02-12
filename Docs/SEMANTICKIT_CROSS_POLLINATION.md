# VecturaKit → SemanticKit: Cross-Pollination Analysis

> Analysis of concrete opportunities for VecturaKit components to improve SemanticKit's semantic code search quality.

---

## Context

**VecturaKit** is a Swift vector database for on-device semantic search with pluggable embedders (7+ model types) and hybrid BM25+vector search.

**SemanticKit** is a semantic code search MCP server using Apple's NLEmbedding (300-dim word averaging) with GPU-accelerated vector search and a multi-stage pipeline.

Both solve vector search problems in Swift but with very different trade-offs. This analysis identifies concrete, verified cross-pollination opportunities based on source code review.

---

## Where VecturaKit Could Improve SemanticKit

### 1. Sentence-Level Transformer Embeddings (HIGH IMPACT)

**SemanticKit's biggest weakness**: `CoreMLEmbeddingProvider` (line 33-303 of `Providers/CoreMLEmbeddingProvider.swift`) uses `NLEmbedding.wordEmbedding(for: .english)` which produces 300-dim vectors by:
1. Tokenizing text into words (`NLTokenizer(unit: .word)`)
2. Getting individual word vectors (`embedding.vector(for: word)`)
3. Averaging all word vectors with vDSP
4. Normalizing the result

This loses sentence structure entirely. "Where is authentication handled?" and "handled authentication where is" produce nearly identical embeddings.

**VecturaKit offers**: `SwiftEmbedder` (line 8-325 of `Embedder/SwiftEmbedder.swift`) wraps 7 model families via the `swift-embeddings` library:
- NomicBERT (768-dim) - sentence-level transformer
- ModernBERT - contextual embeddings
- RoBERTa / XLM-RoBERTa - robust sentence transformers
- BERT - standard transformer
- Model2Vec / StaticEmbeddings - lightweight alternatives

All produce contextual embeddings that understand word order and relationships.

**Concrete integration path**: SemanticKit's `EmbeddingProvider` protocol (line 9-29 of `Protocols/EmbeddingProvider.swift`) is already nearly identical to VecturaKit's `VecturaEmbedder`:

```
SemanticKit EmbeddingProvider     VecturaKit VecturaEmbedder
─────────────────────────────     ──────────────────────────
var dimensions: Int               var dimension: Int
generateEmbedding(for:)           embed(text:)
generateEmbeddings(for:)          embed(texts:)
```

A thin adapter conforming `SwiftEmbedder` to `EmbeddingProvider` would let SemanticKit swap its embedding backend without touching any search logic. The `EmbeddingService` (line 52-58 of `Services/EmbeddingService.swift`) already accepts `(any EmbeddingProvider)?` in its initializer.

**Trade-off**: Transformer models are slower than word averaging (~10-50ms vs ~1ms per embedding). SemanticKit's parallel `TaskGroup` batching in `CoreMLEmbeddingProvider.generateEmbeddings(for:)` (line 164-235) achieves 16k-33k embeddings/sec. With transformers, indexing throughput will drop but query relevance should improve from ~0.70-0.82 to ~0.85-0.95.

**Note on existing BERT provider**: SemanticKit has a `BERTEmbeddingProvider` but it's Linux-only (`#if !os(macOS)`) and uses a Python HTTP server bridge - not native Swift. VecturaKit's `SwiftEmbedder` runs entirely in-process via CoreML/MLTensor.

---

### 2. BM25 Text Search Engine (MEDIUM-HIGH IMPACT)

**SemanticKit's gap is larger than expected**: The grep stage in `HybridSearchService` (line 662-672 of `Services/HybridSearchService.swift`) is a **placeholder that always returns empty results**:

```swift
private func executeGrep(...) async throws -> [SearchResult] {
    // See GitHub Issue #298: Implement actual grep execution via ripgrep
    // For now, return empty to always fall through to semantic search
    return []
}
```

This means the grep fast-path (skip semantic search when >= 5 grep results) never activates. Every query goes through the full semantic pipeline regardless of whether it contains exact keywords.

**VecturaKit has**: A production-ready `BM25Index` (line 60-353 of `SearchEngine/BM25Index.swift`) with:
- Unicode-aware tokenization with diacritic folding
- IDF smoothing (`max(idfArgument, 1e-9)` prevents log(0))
- Tunable k1/b parameters (default 1.2/0.75)
- Incremental add/remove/update operations
- Thread-safe actor isolation
- Lightweight `BM25Document` (~100-200 bytes vs full embeddings)
- `unload()` method for memory management

**Concrete integration path**: Replace or supplement the grep placeholder in `HybridSearchService.search()` with VecturaKit's `BM25Index`. When indexing code chunks, also build a BM25 index. At search time, BM25 provides relevance-ranked keyword results instead of binary grep matches.

**Trade-off**: BM25 requires maintaining a separate inverted index alongside the vector index. Memory cost is low (~200 bytes/doc for `BM25Document`) but adds indexing complexity. The existing `HybridSearchOptions.minGrepResults` threshold (default: 5) would work directly with BM25 results.

---

### 3. Weighted Hybrid Score Combination (MEDIUM IMPACT)

**SemanticKit currently**: Merges refined and broad results using priority-based ordering in `mergeRefinedResults()` (line 823-841 of `Services/HybridSearchService.swift`): refined results first, then unique broad results, sorted by `relevanceScore`. No weighted combination of different signal types.

**VecturaKit offers**: `HybridSearchEngine` (line 46-229 of `SearchEngine/HybridSearchEngine.swift`) with configurable score combination:

```swift
// From BM25Index.swift line 387-395
let normalizedBM25 = min(max(bm25Score / normalizationFactor, 0), 1)
return weight * vectorScore + (1 - weight) * normalizedBM25
```

Key features:
- Configurable `vectorWeight` (0.0-1.0, default 0.5)
- BM25 score normalization to 0-1 range via tunable `normalizationFactor`
- Concurrent execution of both search engines via `async let`
- Result deduplication by document ID with `Dictionary` for O(1) lookup

**Concrete integration path**: If SemanticKit adds BM25 (point 2), it could produce a single combined relevance score per result instead of relying on stage priority ordering.

---

## Where SemanticKit Already Excels (VecturaKit Could Learn)

### GPU-Accelerated Search (SemanticKit >> VecturaKit)
`MetalVectorSearch` (line 26-475 of `Utilities/MetalVectorSearch.swift`) uses `MPSMatrixMultiplication` for `Result = Query x Vectors^T`. Key optimizations:
- `.storageModeShared` for zero-copy GPU access on Apple Silicon
- Batch search API for multiple queries in single GPU dispatch
- Pre-normalized vectors so dot product = cosine similarity
- 10-100x speedup over CPU for 10k+ vectors

### Parallel Batch Embedding (SemanticKit >> VecturaKit)
`CoreMLEmbeddingProvider.generateEmbeddings(for:)` uses a sliding-window `TaskGroup` pattern: initially fills `min(8, activeProcessorCount)` concurrent tasks, then spawns a new task as each completes. This achieves 4-8x speedup (16k-33k embeddings/sec) while maintaining backpressure.

### Multi-Stage Pipeline (SemanticKit >> VecturaKit)
`HybridSearchService` orchestrates 5 stages with per-stage timing metrics and graceful degradation:
1. Grep (fast-path, currently placeholder)
2. Semantic search (core vector similarity)
3. Progressive refinement (re-chunk top files into 10-line windows)
4. LSP symbol enrichment
5. FM-powered reranking

Each stage is independently configurable via `HybridSearchOptions` and failures in optional stages don't break the pipeline.

### Progressive Refinement (SemanticKit >> VecturaKit)
`RefinementChunker` re-chunks top result files into finer 10-line windows, generates embeddings for these, builds a `TemporaryVectorIndex`, and searches it. This zooms in from broad 50-line matches to precise 10-line matches. VecturaKit has nothing comparable.

### SIMD Vector Operations (SemanticKit >> VecturaKit)
Both use Accelerate but SemanticKit uses it more extensively: `vDSP_vaddD` for vector accumulation, `vDSP_vsdivD` for averaging, `vDSP_vdpsp` for double-to-float conversion, `vDSP_svesq` for magnitude. VecturaKit's CPU search uses basic dot product without these optimizations.

---

## Summary: Ranked Opportunities

| # | Opportunity | Impact | Effort | Source |
|---|-----------|--------|--------|--------|
| 1 | Sentence-level transformer embeddings | **HIGH** | Medium | VecturaKit `SwiftEmbedder` + swift-embeddings |
| 2 | BM25 text search replacing grep placeholder | **MEDIUM-HIGH** | Low-Medium | VecturaKit `BM25Index` |
| 3 | Weighted hybrid score combination | **MEDIUM** | Low | VecturaKit `HybridSearchEngine` |

**Recommendation**: Start with #1 since `EmbeddingProvider` protocol already exists and `EmbeddingService` accepts pluggable providers. A thin adapter wrapping `SwiftEmbedder` to conform to `EmbeddingProvider` is the lowest-risk, highest-impact change. Then #2 to replace the grep placeholder with proper relevance-ranked text search. #3 naturally follows from #2.

---

## Verified File Reference

### VecturaKit
| File | Path | Key Content |
|------|------|-------------|
| VecturaEmbedder | `Sources/VecturaKit/Embedder/VecturaEmbedder.swift` | Protocol: `dimension`, `embed(text:)`, `embed(texts:)` |
| SwiftEmbedder | `Sources/VecturaKit/Embedder/SwiftEmbedder.swift` | 7 model families via swift-embeddings |
| BM25Index | `Sources/VecturaKit/SearchEngine/BM25Index.swift` | Full BM25 with incremental ops |
| HybridSearchEngine | `Sources/VecturaKit/SearchEngine/HybridSearchEngine.swift` | Weighted vector+BM25 combination |

### SemanticKit
| File | Path | Key Content |
|------|------|-------------|
| EmbeddingProvider | `Sources/SwiftEmbeddings/Protocols/EmbeddingProvider.swift` | Protocol: `dimensions`, `generateEmbedding(for:)` |
| CoreMLEmbeddingProvider | `Sources/SwiftEmbeddings/Providers/CoreMLEmbeddingProvider.swift` | NLEmbedding word averaging, parallel batching |
| BERTEmbeddingProvider | `Sources/SwiftEmbeddings/Providers/BERTEmbeddingProvider.swift` | Linux-only Python bridge (not native) |
| EmbeddingService | `Sources/SwiftEmbeddings/Services/EmbeddingService.swift` | Pluggable provider, disk caching |
| HybridSearchService | `Sources/SwiftEmbeddings/Services/HybridSearchService.swift` | 5-stage pipeline, grep is placeholder |
| MetalVectorSearch | `Sources/SwiftEmbeddings/Utilities/MetalVectorSearch.swift` | GPU MPS matrix multiplication |
| VectorSearchService | `Sources/SwiftEmbeddings/Services/VectorSearchService.swift` | SIMD cosine similarity, in-memory index |

---

## Next Steps

1. Decide which opportunities to pursue
2. Create implementation plan for chosen opportunities (likely starting with adapter for SwiftEmbedder)
3. Set up branches and tasks
4. Benchmark before/after relevance scores on real code queries
