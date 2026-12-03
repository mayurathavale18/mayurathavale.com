---
title: "nvim-python-native"
weight: -1
date: 2026-12-03
description: "An independent Neovim fork that embeds CPython as an opt-in scripting runtime and runs Python callbacks inside the editor."
tags: ["Neovim", "C", "Python", "Lua", "Systems Programming"]
github: "https://github.com/mayurathavale18/nvim-python-native"
---

I built an experimental Neovim fork that runs `init.py` and Python callbacks
inside the editor process. The same normal-mode keymap toggles a Markdown task
from either `init.lua` or `init.py`.

![Side-by-side Neovim sessions running the same keymap from Lua and Python](/images/nvim-python-native/preview.png)

CPython is opt-in at build time. LuaJIT and the existing `:python3` provider
remain available. The fork generates Python bindings for reading and replacing
the current line and supports keymaps, autocommands, and scheduling callbacks
on the editor thread.

[Source and runnable demo](https://github.com/mayurathavale18/nvim-python-native#try-the-python-demo)
· [Design and benchmark](https://github.com/mayurathavale18/nvim-python-native/blob/master/docs/python-native/DESIGN_PROPOSAL.md)

## Write-ups

- [What happens when a Neovim keymap calls Python?](https://mayurathavale7.substack.com/p/embedding-cpython-in-neovim) follows a keypress from the paired configs into the editor and explains the current-line benchmark.
- [How Neovim keeps a Python keymap callback alive](https://mayatdev1569.medium.com/how-neovim-keeps-a-python-keymap-callback-alive-75e6db2c1f28) uses a self-removing keymap to trace ownership across Neovim and CPython.
