# 🏠 dotfiles

My development environment configuration — optimized for ML/HPC workflows on Linux.

## 📦 What's Included

| Tool | Config |
|------|--------|
| **zsh** | `.zshrc` — aliases, PATH (ROCm, CUDA), completions |
| **tmux** | `.tmux.conf` — mouse support, vim bindings, status bar |
| **neovim** | `nvim/` — LSP (pyright, clangd), treesitter, telescope |
| **git** | `.gitconfig` — aliases, signing, diff settings |
| **Docker** | `docker/` — ROCm & CUDA dev containers |
| **Python** | `pyproject.toml` — default project config |

## 🚀 Quick Install

```bash
# Clone
git clone https://github.com/neuralforge-lab/dotfiles.git ~/dotfiles
cd ~/dotfiles

# Symlink configs
./install.sh

# Or selectively
./install.sh --only zsh,tmux,nvim
```

## 🖥 Screenshot

```
┌──────────────────────────────────────────────────────┐
│  ~/rocm-llm-bench  main ✓                   tmux    │
│──────────────────────────────────────────────────────│
│ $ python bench.py --model llama3-8b --backend rocm  │
│                                                       │
│ [INFO] Loading model on AMD Instinct MI210...        │
│ [INFO] Warmup: 3 iterations...                       │
│ [BENCH] Batch=1   → 42.3 tok/s  (TTFT: 128ms)      │
│ [BENCH] Batch=8   → 187.1 tok/s (TTFT: 95ms)       │
│ [BENCH] Batch=32  → 412.8 tok/s (TTFT: 203ms)      │
│                                                       │
│ ┌─ nvim ─────────────┐  ┌─ htop ──────────────┐     │
│ │ bench.py           │  │ CPU: 23%  MEM: 67%  │     │
│ │                    │  │ GPU: 94%  VRAM: 58G │     │
│ └────────────────────┘  └─────────────────────┘     │
└──────────────────────────────────────────────────────┘
```

## 📄 License

MIT License
