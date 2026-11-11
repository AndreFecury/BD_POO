<div align="center">

<img src="https://raw.githubusercontent.com/AndreFecury/AndreFecury/main/assets/bdpoo.svg" width="480" alt="Banco de dados com Python e Docker" />

# BD_POO · Banco de Dados + POO em Python

Exercícios das disciplinas de **Banco de Dados** e **Programação Orientada a Objetos**: CRUD com SQLite, modelagem em PostgreSQL e um pequeno sistema de notas orientado a objetos.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

## Estrutura

```
BD_POO/
├── BD/                   # CRUD em Python + SQLite
│   ├── db.py             # conexão e criação da tabela usuarios
│   ├── Create.py         # insere usuários de exemplo
│   ├── Read.py           # lista e busca por id
│   ├── Update.py
│   └── Delete.py
├── POO/src/              # sistema de notas orientado a objetos
│   ├── main.py
│   ├── services/media.py           # classe Aluno e cálculo da média ponderada
│   └── controllers/calculo_media.py # nota necessária na prova final
├── schema.sql / seed.sql / queries.sql                     # escola: alunos, cursos, professores, matrículas
├── schema_vendas.sql / seed_vendas.sql / queries_vendas.sql # vendedores e vendas
└── docker-compose.yml    # PostgreSQL 16 + pgAdmin
```

## 1. CRUD com SQLite

Operações básicas sobre uma tabela `usuarios` (nome, e-mail, idade), cada uma em seu próprio script.

```bash
cd BD
python db.py       # cria a tabela
python Create.py   # insere 10 usuários de exemplo
python Read.py     # lista os usuários
python Update.py
python Delete.py
```

## 2. POO: média e prova final

A classe `Aluno` calcula a média ponderada (provas com peso 2,5 e trabalho com peso 2). O controller diz quanto o aluno precisa tirar na prova final, ou se já está aprovado com média 7.

```bash
cd POO
python -m src.main
```

## 3. PostgreSQL com Docker

O `docker-compose.yml` sobe um **PostgreSQL 16** e o **pgAdmin**.

```bash
docker compose up -d
# PostgreSQL em localhost:5432 · pgAdmin em http://localhost:5050
```

Depois, rode os scripts na ordem `schema → seed → queries`. O modelo da escola usa:

- chaves estrangeiras com `ON DELETE CASCADE` e `CHECK` nas notas
- índice em `matriculas(aluno_id)`
- função SQL `media_aluno()` e trigger que registra alterações de nota em `log_notas`
- view `painel_cursos`
- consultas com `JOIN`, `GROUP BY`/`HAVING`, subconsultas e funções de janela (`RANK`, `AVG OVER`)

> As credenciais do `docker-compose.yml` são apenas para uso local.

---

<div align="center"><sub>Feito por <a href="https://github.com/AndreFecury">André Fecury</a> · Manaus, AM</sub></div>
