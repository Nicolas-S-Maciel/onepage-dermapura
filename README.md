# One-Page DermaPura Cosméticos

![CI/CD](https://github.com/Nicolas-S-Maciel/onepage-dermapura/actions/workflows/deploy.yml/badge.svg)

One-page da **DermaPura Cosméticos** publicada na AWS com pipeline de CI/CD.
Projeto do **LAB11 – Projeto Cloud** (Devops-LAB, UniSenai, Turma A, nov/2026).

## Identificação

| Item | Informação |
|---|---|
| Case | Case 3 – Cosméticos · Higiene Pessoal |
| Foco | Conformidade regulatória · validação de sistemas (CSV) · governança em ambientes regulados |
| Integrantes | Nícolas Silva Maciel (RA 26128017) |
| | Lucas Rodrigues Daneil (RA 26128344) |

## Arquitetura

```mermaid
flowchart LR
    A[Desenvolvedor] -->|push na main| B[GitHub]
    B --> C[GitHub Actions]
    C -->|CI: valida e build Docker| C
    C -->|CD: deploy via SSH| D[AWS EC2]
    D --> E[Docker + Nginx]
    F[Usuário] -->|HTTP porta 80| E
```

| Componente | Função |
|---|---|
| **Amazon EC2** | Servidor (Ubuntu) que hospeda o container |
| **GitHub** | Repositório e rastreabilidade do código |
| **GitHub Actions** | Pipeline de CI/CD |
| **Docker** | Empacota a página em uma imagem `nginx:alpine` |

## Como funciona o pipeline

O workflow [`deploy.yml`](.github/workflows/deploy.yml) roda a cada push na branch `main`:

1. **CI – Validar e construir imagem:** confere o `index.html` e constrói a imagem Docker usando o `Dockerfile`.
2. **CD – Publicar na EC2:** só executa se o CI passar. Acessa a EC2 por SSH, atualiza o código, reconstrói a imagem, troca o container e testa se a página responde.

Segredos usados (cadastrados em *Settings → Secrets and variables → Actions*):
`EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`.

## Como testar localmente

Com o Docker instalado:

```bash
docker build -t onepage .
docker run -d --name onepage -p 8080:80 onepage
```

Abra `http://localhost:8080` no navegador.

## Estrutura do repositório

```
.
├── index.html                  # one-page do case
├── Dockerfile                  # imagem nginx:alpine com a página
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml          # pipeline CI/CD
```

## Relação com validação de sistemas (CSV)

| Prática em ambiente regulado | No projeto |
|---|---|
| Controle de mudanças | Commits no GitHub com autor, data e mensagem |
| Verificação antes de liberar | Job de CI valida e constrói antes de publicar |
| Implantação padronizada | Job de CD executa sempre os mesmos comandos |
| Trilha de auditoria | Histórico de execuções do GitHub Actions |
