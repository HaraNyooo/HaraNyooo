### Hi, I'm Shidqi (`HaraNyooo`) 👋

Self-taught PC hardware technician, Linux user, and local LLM enthusiast based in **Bandung, Indonesia**.  
I spend my time tuning consumer hardware, troubleshooting Linux/GPU drivers, and running open-weights LLMs locally under strict memory budgets.

---

### 🖥️ Daily Driver & Test Bench
* **CPU:** AMD Ryzen 5 5600 (6C/12T)
* **GPU:** XFX Swift AMD Radeon RX 9060 XT 16GB (Triple Fan)
* **RAM:** 32GB DDR4-3200MHz (manually tuned)
* **OS:** Arch Linux (KDE Plasma / Wayland) + Windows 11 Dual-Boot
* **Inference & Networking:** `llama.cpp` (`llama-server` / ROCm & Vulkan), LM Studio, KoboldCpp, SillyTavern, Tailscale

---

### 📂 What I Share Here & on Hugging Face
* **[Local LLM VRAM & System RAM Offload Guide](https://github.com/HaraNyooo/local-llm-vram-guide)** — Practical GGUF quantization and layer-offload chart for 4GB–32GB GPUs (8K context, Q8 KV cache, 4GB system RAM offload ceiling).
* **[RX 9060 XT `llamacpp.ini` Presets](https://huggingface.co/collections/HaraNyoo/rx-9060-xt-16gb-32gb-3200mhz-ryzen-5-5600-avx2)** — Hardware-tuned `llamacpp.ini` configs featuring `n-cpu-moe` expert splits, core-matched thread allocation (`threads=6`, `threads-batch=10`), and `ngram-mod,draft-mtp` speculative decoding.
* **[Hugging Face (`HaraNyoo`)](https://huggingface.co/HaraNyoo)** — Long-context model evaluations (up to 75K context), finetune comparisons, and GGUF collections.
