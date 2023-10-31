1) Download Oobabooga from their oficial repo: https://github.com/oobabooga/text-generation-webui
2) Download Ai model: https://huggingface.co/TheBloke/Mistral-7B-OpenOrca-GPTQ
3) change setting according to my seeting 
     * Temperature: `0,01`
     * Set instruction template to `OpenOrca-Platypus2`
     * Set model loader to `ExLlama_HF`

4) use this start script: `python server.py --chat --extensions api`


