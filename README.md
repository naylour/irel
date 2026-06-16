# irsal

A Telegram bot framework for Zig.

## Why

The Telegram bot ecosystem has some excellent libraries. [aiogram](https://aiogram.dev) brought async Python to bots with a clean, decorator-based handler system and powerful middleware. [grammY](https://grammy.dev) made TypeScript bots feel natural with composable plugins. [teloxide](https://github.com/teloxide/teloxide) showed what idiomatic Rust looks like for this problem — type-safe, composable, expressive.

Each of these succeeded by embracing their language rather than fighting it.

irsal does the same for Zig. The goal is a full-featured bot framework — routing, middleware, filters, FSM — that feels at home in the language. Explicit allocators, comptime-powered type safety, errors you can't accidentally ignore. You get the ergonomics of aiogram without the hidden magic.

You shouldn't have to choose between convenience and control. irsal tries to give you both.

## What it is

irsal is a Telegram bot framework built on top of the [Telegram Bot API](https://core.telegram.org/bots/api). It handles the low-level work — HTTPS requests, JSON serialization, response parsing — and provides a high-level system for building bots:

- **Router** — dispatch updates to handlers based on type and filters
- **Filters** — comptime-checked conditions on updates (`text`, `from`, `chat` and more)
- **Middleware** — explicit handler chains for logging, authorization, rate limiting
- **FSM** — finite state machine for multi-step conversations, with a pluggable storage backend

Everything is explicit. No global state, no hidden registration, no runtime reflection. You initialize what you need, pass it where it's needed, and own everything you allocate.

## Goals

- **Familiar developer experience** — inspired by aiogram, grammY, and teloxide, adapted for Zig
- **Zero hidden allocations** — every function that allocates takes an explicit `std.mem.Allocator`
- **Comptime type safety** — filters and method builders are validated at compile time, not runtime
- **Pluggable FSM storage** — bring your own backend (in-memory, Redis, SQLite)
- **Minimal dependencies** — built on Zig's standard library

## Non-goals

- Webhook server
- MTProto / Telegram client API (Bot API only)

## Status

Early development. The library is not ready for production use.
