# GenFit

Aplicação web que gera rotinas de treino personalizadas com um modelo de linguagem rodando localmente.

O usuário informa peso, altura, objetivo, tempo disponível por dia e quantos dias por semana quer treinar. O GenFit monta um prompt com esses dados, envia para o **Llama 3.2 via Ollama** e devolve uma rotina detalhada em Markdown — com aquecimento, exercícios principais e alongamento — que fica salva na conta do usuário.

## Como funciona

```
Formulário (peso, altura, objetivo, tempo, dias/semana)
        │
        ▼
Flask  ──►  prompt em pt-BR  ──►  Ollama (localhost:11434)
                                      │  modelo: llama3.2
                                      ▼
                              rotina em Markdown
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
           renderizada em HTML                 salva no banco
           (página de resultado)          (ligada ao usuário logado)
```

## Stack

- **Backend:** Python + Flask
- **Autenticação:** Flask-Login (cadastro, login, logout e rotas protegidas)
- **Banco de dados:** SQLite via Flask-SQLAlchemy
- **IA:** Llama 3.2 rodando localmente com [Ollama](https://ollama.com), chamado pela API HTTP local (`/api/generate`)
- **Renderização:** Markdown convertido para HTML na página de resultado

Rodar o modelo localmente significa que nenhum dado do usuário sai da máquina e não há custo por requisição — em troca, a geração depende do hardware local.

## O prompt

A rotina é gerada a partir de um prompt montado com os dados do formulário:

```text
Crie uma rotina de exercícios para uma pessoa com as seguintes características:
- Peso: {peso} kg
- Altura: {altura} cm
- Objetivo: {objetivo}
- Tempo de treino: {tempo} minutos por dia
- Dias de treino por semana: {dias}

A rotina deve ser detalhada e incluir aquecimento, exercícios principais
e alongamento. Gere o texto em markdown, mas não liste os exercícios
por numeração.
```

Exemplo de entrada: 80 kg, 175 cm, objetivo de hipertrofia, 60 minutos por dia, 4 dias por semana. A saída é uma rotina em Markdown organizada por dia, com aquecimento, exercícios principais e alongamento.

## Rotas principais

| Rota | O que faz |
| --- | --- |
| `/` | Página inicial |
| `/register` | Cadastro de usuário |
| `/login` / `/logout` | Autenticação |
| `/form` | Formulário de dados do treino (requer login) |
| `POST /generate` | Gera a rotina com o Ollama e salva no banco |
| `/plan` | Mostra o plano mais recente do usuário (requer login) |
| `/dashboard` | Painel do usuário (requer login) |

## Modelo de dados

- **Usuario:** `id`, `nome`, `email` (único), `senha`
- **WorkoutPlan:** `id`, `plan_data` (rotina em Markdown), `created_at`, `user_id` (chave estrangeira para o usuário)

## Como rodar

Pré-requisitos: Python 3 e [Ollama](https://ollama.com) instalado.

```bash
# 1. Clone o repositório
git clone https://github.com/Gabriel-olimpio/genfit-app.git
cd genfit-app

# 2. Crie e ative o ambiente virtual
python -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate         # Windows

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Baixe o modelo (em outro terminal, deixe o Ollama rodando)
ollama pull llama3.2

# 5. Rode a aplicação
python app.py
```

Acesse em http://127.0.0.1:5000, crie uma conta, faça login e preencha o formulário de treino.

## Limitações e próximos passos

- Senhas ainda são armazenadas sem hash e a `SECRET_KEY` está fixa no código — migrar para hash de senha e variável de ambiente.
- Sem testes automatizados ainda.
- A geração é síncrona: a página espera o modelo terminar de responder.
- Histórico de planos: hoje só o plano mais recente é exibido em `/plan`.

## Autor

Gabriel Olímpio — [@Gabriel-olimpio](https://github.com/Gabriel-olimpio)
