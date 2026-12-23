
- Exploring LLMs, their usecases, and methods to integrate in dev workflow


- running llms, locally using Ollama 
    - ollama is a library that lets us host models on our maching locally.
    - Ollama as a tool that makes it easy to:
        - Download existing open-source LLMs.
        - Run those models on our own computer.
        - Interact with them through a terminal.
        - Expose them through a local API.
        - Connect them to applications we're developing.

    - download ollama for mac from web
    - confirm download >> ollama --version
    - to know where executable is located >> which 
    
    - Now, to download and run any models locally 
        - explore different models from the library
        -- local machines hardware and ram is indeed a threshhold.
        -- for a 16 gb, macbook, can run only 4 - 8 billion parameter models
            -- ok for regular, low thinking tasks like summarizing reports, answering basic questionaires, etc.
            -- limited capability

        - to run >> ollama run qwen3:8b
        -- here qwen3 is a model trained on 8 billion parameters
        - some other models inclue
            - Gemma 3 4B
            - Llama 3.2 3B
        -- The first time we execute this command, Ollama downloads the model files. Subsequent runs reuse the downloaded files.

    - ollma commands and their use cases : 
        -- ollama list	                    Show downloaded models
        -- ollama pull qwen3:8b	            Download a model
        -- ollama run qwen3:8b	            Run a model
        -- ollama ps	                    Show currently loaded models
        -- ollama stop qwen3:8b	            Stop a running model
        -- ollama rm qwen3:8b	            Delete a downloaded model


    - to integrate ollama in our applications, we can call its local api
    - http://localhost:11434 - the default api address for ollama http api.

    - command to get started:
        curl http://localhost:11434/api/chat \
        -H "Content-Type: application/json" \
        -d '{
            "model": "qwen3:8b",
            "messages": [
            {
                "role": "user",
                "content": "Explain RAG in simple words."
            }
            ],
            "stream": false
        }'