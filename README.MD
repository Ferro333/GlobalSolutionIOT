# 🤖 Módulo de IA: Recomendações e Análise de Vagas

Este é um módulo de API desenvolvido em **FastAPI** que utiliza a **API do Google Gemini** (modelo `gemini-2.5-flash`) para fornecer serviços de Inteligência Artificial para estudantes e profissionais.

### Funcionalidades Principais:

1.  **`/recomendacoes` (POST):** Gera recomendações personalizadas de cursos, carreiras e trilhas de estudo com base no perfil do usuário e dados de IoT/IoB (comportamento de estudo).
2.  **`/resumo-vaga` (POST):** Recebe a descrição completa de uma vaga de emprego e o perfil do usuário (opcional), retornando um resumo, requisitos e uma análise de adequação.

---

## 🚀 Instruções de Configuração e Uso

Siga estes passos para rodar a aplicação localmente.

### 1. Pré-requisitos

Você precisa ter o **Python** (recomendado 3.10+) instalado.

### 2. Instalação das Dependências

Instale as bibliotecas necessárias listadas no `requirements.txt`:

```bash
pip install -r requirements.txt


4. Executar a API
Inicie o servidor Uvicorn a partir da pasta raiz do projeto:
uvicorn main:app --reload


5. Testar os Endpoints
Abra seu navegador e acesse a documentação interativa (Swagger UI) para testar as funções de IA:

[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)