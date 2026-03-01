
```shell
uv pip install llama-cpp-python[server]

# サーバー起動
uv run python -m llama_cpp.server \
  --model ./qwen3-gguf/qwen3-0.6b-q4_k_m.gguf \
  --port 8000
```