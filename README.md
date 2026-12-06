# Giraffe_local_AI_Bench
Interactive local reproduction of Giraffe Bench using Qwen4-35B-A3B, Ollama and GGUF.

# 🦒 Local Giraffe Bench

An experiment in local AI-powered code generation using Alibaba's Qwen4-35B-A3B.

The goal was to recreate an animated 3D giraffe scene using a locally running LLM, without relying on cloud-based AI APIs.

## 🚀 Live Demo

- ☀️ [Giraffe by Day] (https://github.com/Fabianuni/Giraffe_local_AI_Bench/day/)
- 🌙 [Giraffe by Night](https://github.com/Fabianuni/Giraffe_local_AI_Bench/night/)) – A night-time variation was also added for comparison

## 🖥️ Hardware & Stack

| Component | Configuration |
|---|---|
| Hardware | MacBook Air M5 |
| Memory | 32 GB Unified Memory |
| Model | Qwen4-35B-A3B |
| Quantization | Q4_K_M (GGUF) |
| Runtime | Ollama |
| Coding Agent | Pi |
| 3D Framework | Three.js |

## 📝 Generation Prompt

Create a detailed, animated 3D scene using Three.js, featuring a realistically proportioned giraffe walking naturally through an African savanna landscape.

The environment should include a warm sunset near the horizon, moving clouds, detailed grass, natural lighting and atmospheric depth.

**Technical requirements:**
- Entirely client-side execution in a standard browser.
- No backend or server-side processing.
- Load dependencies directly in the browser.
- Smooth animation and reasonable performance on consumer hardware.
- Deliver a directly runnable HTML implementation.

**Time constraint:** Approximately 10 minutes.

## 🔬 Technical Notes

The experiment was successfully completed using the GGUF quantized model through Ollama.

MLX was also explored but encountered memory limitations in my particular setup. The GGUF approach proved to be the practical solution.

Qwen4-35B-A3B is a Mixture-of-Experts model with approximately 35 billion total parameters and 3 billion active parameters per token.

## 🙌 Credits & References

- Inspiration: [heise / c't 3003](https://www.youtube.com/@ct3003)
- Model: [Qwen](https://huggingface.co/Qwen)
- Runtime: [Ollama](https://ollama.com/)
- Coding Agent: [Pi](https://github.com/badlogic/pi-mono)
- 3D Framework: [Three.js](https://threejs.org/)

Thanks to heise and c't 3003 for the inspiration!

## 📄 License

Original project code: MIT License.

Qwen model: Apache 2.0.

Third-party libraries and assets remain subject to their respective licenses.
