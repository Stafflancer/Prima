The Node entry point and its helpers come from source-map-resolve 0.5.2, the
version used by snapdragon in this project. The decoder wrapper reads the
default export from decode-uri-component 0.5.1. Node 22.13 or later can load
that ESM package from the resolver's CommonJS code.

This copy serves Drupal's Node development tooling. Remove the local Yarn
resolution once the legacy snapdragon dependency is replaced.
