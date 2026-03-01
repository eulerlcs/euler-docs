- modelscope
- huggingface_hub

nvidia-smi

### docker image
- /vllm/vllm-openai
- prepair: install nvidia container toolkit
- open-webui



## LLM高速推論ライブラリ「vLLM」を試す
https://zenn.dev/kun432/scraps/f3387e57b85d67

```
mkdir vllm-work && cd vllm-work
uv venv --python 3.12

uv pip install vllm 
```


## hugging face repo token
2602write

## GPUを使わずにWindowsでローカルLLMを動かす
https://zenn.dev/nwth/articles/202511-local-llm


```
uv pip uninstall vllm
uv pip install vllm[cpu]
vllm serve "jnjj/LLaMa3-xdfg-cpu" --device cpu
VLLM_TARGET_DEVICE=cpu vllm serve "jnjj/LLaMa3-xdfg-cpu" --device cpu


uv pip install "python-dev-tools"
sudo apt-get install -y python3.12-dev

sudo apt-get install -y libnuma-dev
sudo apt-get install -y g++

vllm serve "jnjj/LLaMa3-xdfg-cpu" --trust-remote-code

vllm serve "Qwen/Qwen2.5-0.5B-Instruct"

vllm serve "rippertnt/Qwen3-0.6B-Q4_K_M-GGUF"



hf download rippertnt/Qwen3-0.6B-Q4_K_M-GGUF qwen3-0.6b-q4_k_m.gguf --local-dir ./qwen3-gguf

hf download rippertnt/Qwen3-0.6B-Q4_K_M-GGUF  --local-dir ./qwen3-gguf-all


vllm serve ./qwen3-gguf/qwen3-0.6b-q4_k_m.gguf \ --tokenizer "Qwen/Qwen3-0.6B" \ --load-format gguf \ --max-model-len 8192



```


```
uv pip install llama-cpp-python[server] --break-system-packages

python -m llama_cpp.server \ --model ./qwen3-gguf/qwen3-0.6b-q4_k_m.gguf \ --port 8000

```

