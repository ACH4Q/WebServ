# WebServ

HTTP/1.1 web server from scratch in C++

**Author:** Achaq Mohammed Amine ([@ACH4Q](https://github.com/ACH4Q))  
**Context:** 1337 / ALX / personal lab work

## Overview

Implement a standards-oriented **HTTP/1.1** server in modern C++: sockets, request parsing, routing, static files, and CGI — without relying on a framework.

## Highlights

- HTTP/1.1 request/response handling in C++
- Non-blocking I/O and multi-client handling (curriculum scope)
- Config-driven virtual hosts / routes where implemented
- Static site + CGI execution paths

## Repository layout

- `Makefile`
- `README.md`
- `config`
- `includes`
- `srcs`
- `www`

## Build / run

`make` then run the binary with a config from `config/`

## Notes

- Prefer the subject PDF or local `Makefile` when instructions differ by folder.
- Early commits may be student-era — this README is the current entry point.

## License

Educational / portfolio use unless a `LICENSE` file is present.
