FROM rust:latest

# Install essential build tools and libraries (e.g., OpenSSL for async HTTP clients)
RUN apt-get update && apt-get install -y \
    build-essential \
    pkg-config \
    libssl-dev \
    git \
     && rm -rf /var/lib/apt/lists/*

# Install standard Rust development components
RUN rustup component add rustfmt clippy

WORKDIR /workspace
