# ProofData

ProofData is a verifiable dataset distribution layer for AI training pipelines built on Shelby.

## Problem

AI models today are often trained on datasets with unclear provenance.  
This creates legal and trust issues around copyrighted content, licensed media, and user-consented datasets.

## Solution

ProofData uses Shelby's verifiable global object storage to distribute AI datasets with cryptographic proof of every read.

Each dataset includes metadata about:

- origin
- licensing
- integrity

AI training pipelines can fetch datasets through an API while verifying authenticity.

## Why Shelby

Shelby enables:

- global object storage without replication
- cryptographic read verification
- low egress costs for large AI datasets
- deterministic global delivery

This makes Shelby ideal infrastructure for trusted AI dataset distribution.

## Planned MVP

- Dataset upload to Shelby storage
- Metadata + provenance tracking
- API for dataset retrieval
- Verification of dataset reads

## Vision

ProofData aims to become a trusted infrastructure layer for AI training data, enabling companies and researchers to build models on datasets they can audit and trust.
