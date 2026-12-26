# Stag Market

[![tests](https://github.com/sofiaksoder/stag-market/actions/workflows/ci.yml/badge.svg)](https://github.com/sofiaksoder/stag-market/actions/workflows/ci.yml)

A stock exchange matching engine written from scratch in C++20, with Python bots and a React UI. The demo runs in your browser through WebAssembly.

**[Live demo](https://sofiaksoder.github.io/stag-market/)**

![Stag Market demo](docs/demo.gif)

## Highlights

- Limit and market orders with price-time priority, cancel and modify.
- About 170 ns (p50) to add a resting order, and 5.7M mixed operations per second (Intel i5-8257U, one thread).
- Sequenced market data with gap recovery.
- Deterministic replay from an append-only journal.

## Performance

| change | add p50 | throughput |
|---|---:|---:|
| `std::map` of `std::list` | 269 ns | 2.1M/s |
| Flat price levels, intrusive FIFO, order pool | 174 ns | 3.0M/s |
| Open-addressed ID map | 169 ns | 5.7M/s |

## Run it

    cmake -S . -B build -DSTAG_SANITIZE=ON && cmake --build build
    ./build/stag_gateway 9000      # start the exchange
    python3 bots/bot.py 9000 10    # in a second terminal: trade for 10s

## More

- [Design and development](docs/design.md): architecture, benchmarks, build and run instructions
- [Trading guide](docs/trading-guide.md): how to use the demo

The name comes from a "stag": a trader who buys shares at an IPO and sells them as soon as trading opens.

Simulated market, not financial software.
