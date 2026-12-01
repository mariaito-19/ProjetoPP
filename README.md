<div align="center">

<img src="assets/project-showcase.svg" width="100%" alt="ProjetoPP — Sistema de reserva de salas e laboratórios" />

<img src="https://img.shields.io/badge/Status-Em%20desenvolvimento-8175AB?style=for-the-badge" alt="Em desenvolvimento"/>
<img src="https://img.shields.io/badge/Projeto-COTUCA-53658F?style=for-the-badge" alt="Projeto acadêmico COTUCA"/>

[Sobre o projeto](#-sobre-o-projeto) · [Arquitetura](#arquitetura) · [Execução local](#execução-local) · [Estado atual](#estado-atual)

</div>

## ✦ Sobre o projeto

Projeto acadêmico do COTUCA voltado à gestão e reserva de espaços. A versão atual conecta uma interface web a uma API e ao SQL Server, com cadastros e listagens de usuários, salas e laboratórios.

## ✦ Stack tecnológica

<div align="center">
<img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,nodejs,express&perline=6" alt="Next.js, React, TypeScript, Tailwind CSS, Node.js, Express"/>
</div>

| Camada | Tecnologias |
| --- | --- |
| Interface | Next.js, React, TypeScript, Tailwind CSS |
| API | Node.js, Express |
| Persistência | SQL Server, mssql |
| Segurança | bcrypt e implementação inicial de JWT |

## Arquitetura

```mermaid
flowchart LR
    A["Interface web<br/>Next.js / React"] -->|HTTP| B["API Express<br/>Rotas e controllers"]
    B --> C["Models"]
    C --> D[("SQL Server")]
```

```text
frontend/
  app/          # Páginas
  componente/   # Componentes compartilhados
backend/
  src/
    routes/      # Rotas HTTP
    controllers/ # Tratamento das requisições
    models/      # Consultas e gravações
    config/      # Conexão com SQL Server
  server.js
  .env.example
```

## Execução local

**Pré-requisitos:** Node.js, npm e SQL Server com as tabelas esperadas pelos modelos. Esta versão não inclui o script de criação do banco.

Clone o projeto:

```bash
git clone https://github.com/mariaito-19/ProjetoPP.git
cd ProjetoPP
```

**Terminal 1 — Backend**

```bash
cd backend
npm ci
```

Copie `.env.example` para `.env` e configure `PORTA`, `CONNECTION_STRING` e `JWT_SECRET` com valores locais. Não publique credenciais.

```bash
node server.js
```

**Terminal 2 — Frontend** (a partir da raiz do projeto)

```bash
cd frontend
npm ci
npm run dev
```

Abra a URL informada pelo Next.js. A interface usa a API em `http://localhost:8080`.

## Estado atual

| Funcionalidade | Situação |
| --- | --- |
| Cadastro e listagem de usuários | Presente no código |
| Cadastro e listagem de salas | Presente no código |
| Cadastro e listagem de laboratórios | Presente no código |
| Tela de status | Provisória |
| Autenticação | Incompleta |
| Fluxo de reservas | Ainda não presente nesta versão |
| Testes automatizados do backend | Não configurados |

### Próximas etapas sugeridas

- [ ] Disponibilizar script SQL de inicialização.
- [ ] Completar autenticação: registrar rotas, implementar `Usuario.buscarPorLogin` e preencher `authRoutes.js`.
- [ ] Implementar fluxo de reservas.
- [ ] Adicionar testes automatizados.
- [ ] Registrar imagens reais das telas após execução local.

A verificação anterior cobriu a sintaxe JavaScript do backend. A integração com o banco e a aplicação completa não foram executadas nesta revisão. As dependências, arquivos gerados e o .env original foram excluídos do pacote publicado.

## Créditos

Maria Fernanda Ito, com colaboração de Thiago.

---

<div align="center">

[← Voltar ao portfólio](https://github.com/mariaito-19) · [Currículos](https://github.com/mariaito-19/curriculo)

</div>
