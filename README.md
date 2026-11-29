# API REST de Gestão de Alunos

API REST em Python e Flask para cadastrar, consultar, atualizar e remover alunos, com validação e serialização de dados via Marshmallow.

## Tecnologias
Python, Flask, Marshmallow, Git

## Estrutura do projeto
[liste as pastas e arquivos principais, ex.: app.py, schemas.py, routes/]

## Como executar
1. Clone o repositório: `git clone https://github.com/jardeldias/pythonrestful`
2. Crie e ative um ambiente virtual: `python -m venv venv`
3. Instale as dependências: `pip install -r requirements.txt`
4. Inicie a API: `[comando que você usa]`

## Endpoints
| Método | Rota | Descrição |
| --- | --- | --- |
| GET | [/alunos] | Lista os alunos |
| POST | [/alunos] | Cria um aluno |
| [...] | [...] | [...] |

## Exemplo
Requisição: `POST [/alunos]`
{ "nome": "[...]", ... }

Resposta: `201 Created`
{ ... }

## Decisões de projeto
- Validação e serialização isoladas em Marshmallow, separadas das rotas.
- Clean Code e responsabilidade única por componente.
- Dados mantidos em [memória/estrutura simulada], sem banco real.

## Próximos passos
- Persistência em banco de dados (SQL)
- Testes automatizados
