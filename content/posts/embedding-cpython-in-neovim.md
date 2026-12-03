---
title: "What happens when a Neovim keymap calls Python?"
date: 2026-12-02T13:40:44+05:30
description: "A walkthrough of a Neovim fork with embedded CPython, paired Lua and Python configs, and a benchmark against the Python provider."
tags: ["Neovim", "Python", "Systems Programming"]
---

I built an experimental Neovim fork and ran the same keymap from `init.lua`
and `init.py`. The walkthrough follows that keypress into embedded CPython
and back into the editor's C API.

I started by tracing Neovim's Lua integration in LLDB. The article shows how
that shaped the Python bindings, why the editor thread runs the callback, and
what the debugger revealed about who owns a string as it crosses the boundary.
It also explains a benchmark of repeated synchronous line reads through
embedded CPython and Neovim's existing Python provider.

[Read the full walkthrough on Substack](https://mayurathavale7.substack.com/p/embedding-cpython-in-neovim) ·
[Project and runnable demo](/projects/nvim-python-native/)
