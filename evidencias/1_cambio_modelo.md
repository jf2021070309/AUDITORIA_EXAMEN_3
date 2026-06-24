# Evidencia 1: Cambio de Modelo a smollm:360m

Se modificó el archivo `backend/main.py` para usar el modelo `smollm:360m`.

### Cambio Realizado (diff)

```python
- llm = OllamaLLM(model="llama3.1:8b", temperature=0, base_url="http://host.docker.internal:11434")
+ llm = OllamaLLM(model="smollm:360m", temperature=0, base_url="http://host.docker.internal:11434")
```
![alt text](image.png)

El cambio garantiza que LangChain y FastAPI utilizarán `smollm:360m` conectándose a Ollama host en `11434`.
