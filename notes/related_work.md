# Related Work Notes

This file summarizes the public related-work positioning for the FRAIL paper.

It is non-operational.

## RAG

Retrieval-Augmented Generation combines language generation with access to external retrieved knowledge.

FRAIL is related to RAG because it also values source grounding and non-parametric context.

However, FRAIL is not only a retrieval layer.

Its contribution is the organization of inference across multiple scales.

## RAPTOR and recursive retrieval

RAPTOR is relevant because it uses recursive embedding, clustering, and summarization to build a tree over documents.

FRAIL is related to this idea, but it generalizes recursion beyond document indexing.

FRAIL applies a recurring reasoning cycle across chunks, documents, corpora, queries, evidence traces, and prior context.

## GraphRAG

GraphRAG is relevant because it uses graph structures and community summaries to support global questions over corpora.

FRAIL does not replace graph-based retrieval.

It can be understood as an inferential organization layer that may interact with graph structures.

## Small Language Models

Small language models are relevant because they support more efficient, local, on-device, edge, and resource-constrained deployment.

Much of the SLM literature focuses on model architecture, compression, pruning, quantization, training, and evaluation.

FRAIL is complementary.

It focuses on the architecture of inference around the model.

## FRAIL positioning statement

FRAIL should be positioned carefully.

It should not claim to replace RAG, RAPTOR, GraphRAG, or efficient inference systems.

Its claim is narrower and more defensible:

    Low-resource local AI is not only a model optimization problem.
    It is also an inferential organization problem.

FRAIL contributes the concept of fractal inference geometry:

    retrieve -> summarize -> link -> verify -> emit

applied across multiple scales.
