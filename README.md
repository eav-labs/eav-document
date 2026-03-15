# Arquitetura do Sistema — EAV Comunica

## Visão Geral

A arquitetura do sistema **EAV Comunica** utiliza uma abordagem **desacoplada entre Frontend e Backend**, onde cada componente é hospedado em ambientes diferentes e integrado através de **DNS, HTTP e Reverse Proxy (Nginx)**.

Essa estratégia melhora:

- Escalabilidade
- Segurança
- Performance
- Independência de deploy

---

# Domínios

| Tipo | URL | Destino |
|-----|-----|-----|
| Frontend | https://app.eavcomunica.com.br | Vercel |
| Backend / API | https://eavcomunica.com.br | VPS Hostinger |

---

# Infraestrutura

## Frontend

- Plataforma: **Vercel**
- Responsável por:
  - Servir a aplicação web
  - Renderizar a interface do usuário
  - Consumir APIs do backend
  - Gerenciar autenticação do usuário

Tecnologias possíveis:
React
Next.js
TypeScript

---

## Backend

Hospedado em:
VPS Hostinger

Responsabilidades:

- Lógica de negócio
- Persistência de dados
- APIs REST
- Integrações externas

Exemplo de stack possível:
Java + Spring Boot
MongoDB Atlas
AWS Services (opcional)

---

## Reverse Proxy

Tecnologia utilizada:
Nginx

Rodando na mesma **VPS do backend**.

Responsável por:

- Receber requisições HTTP
- Redirecionar para backend interno
- Gerenciar headers
- Preparar ambiente para escalabilidade

---

# Fluxo de Requisições

## 1 — Usuário acessa a aplicação
https://app.eavcomunica.com.br

---

## 2 — DNS resolve o domínio

O DNS aponta o subdomínio para:
Vercel

---

## 3 — Vercel entrega o Frontend

O navegador carrega a aplicação.

---

## 4 — Frontend realiza chamadas para API
https://eavcomunica.com.br

---

## 5 — DNS resolve o domínio principal

Aponta para:
VPS Hostinger

---

## 6 — Nginx recebe a requisição

O servidor Nginx atua como **reverse proxy**.

---

## 7 — Nginx encaminha para backend

Exemplo:
localhost:8080

---

## 8 — Backend processa e retorna resposta

Fluxo final:
Backend → Nginx → Frontend → Usuário

---

# Diagrama da Arquitetura
![diagrama-arquitetura.png](images/diagrama-arquitetura.png)

---

# Representação Visual
![arquitetura-visual.png](images/arquitetura-visual.png)
