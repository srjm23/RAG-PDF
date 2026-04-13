# Chatbot RAG com Personas

## Descrição
Este projeto implementa um chatbot baseado em **RAG (Retrieval-Augmented Generation)** utilizando Python. O sistema responde perguntas com base em documentos PDF, garantindo respostas mais precisas e contextualizadas.

## ⚙️ Tecnologias Utilizadas
- Python
- FAISS (busca vetorial)
- Sentence-Transformers (embeddings)
- GPT4All (Llama 3)
- PyMuPDF (leitura de PDFs)
- Google Colab + Google Drive
- ipywidgets (interface)

## Fluxo do Sistema
1. **Leitura de PDFs**: Os arquivos são carregados do Google Drive.
2. **Extração de texto**: O conteúdo é extraído utilizando PyMuPDF.
3. **Geração de embeddings**: O texto é convertido em vetores semânticos.
4. **Indexação**: Os vetores são armazenados no FAISS.
5. **Consulta**:
   - A pergunta do usuário é transformada em embedding
   - O sistema busca os trechos mais relevantes
   - O modelo Llama 3 gera a resposta com base no contexto

## Personas
O sistema suporta diferentes estilos de resposta:
- SRE Júnior
- Engenheiro de Software Pleno
- SRE Sênior
- Tech Lead

Cada persona adapta o nível técnico, linguagem e abordagem da resposta.

## Como Executar
1. Instale as dependências:
```bash
pip install faiss-cpu sentence-transformers gpt4all ipywidgets PyMuPDF
```

2. Monte o Google Drive no Colab
3. Defina o caminho dos PDFs
4. Execute o script
5. Utilize a interface para fazer perguntas

## Benefícios
- Redução de respostas incorretas (alucinações)
- Uso de dados privados e atualizados
- Sem necessidade de fine-tuning
- Respostas contextualizadas
- Adaptação por perfil de usuário

## Estrutura
- `carregar_documentos()`: leitura e extração dos PDFs
- `responder_pergunta()`: busca + geração de resposta
- Interface com widgets para interação

## Resultado
O sistema entrega respostas mais confiáveis e alinhadas ao contexto dos documentos, sendo aplicável em cenários corporativos, educacionais e técnicos.
