## Laíssa Neves

Desenvolvedora de software. Trabalho entre engenharia e produto, com front-end em React, Next.js, Angular e React Native, back-end em Node.js e .NET, e agentes de IA integrados aos sistemas.

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" height="30" alt="typescript logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" height="30" alt="javascript logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="30" alt="react logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" height="30" alt="nextjs logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/angularjs/angularjs-original.svg" height="30" alt="angular logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" height="30" alt="tailwind logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" height="30" alt="nodejs logo" />
  <img width="12" />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/express/ffffff" />
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" height="30" alt="express logo" />
  </picture>
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" height="30" alt="csharp logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dotnetcore/dotnetcore-original.svg" height="30" alt="dotnet logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="30" alt="postgresql logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg" height="30" alt="sql server logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="30" alt="docker logo" />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="30" alt="git logo" />
</div>

### Projetos

Projetos de estudo com dados fictícios, todos com testes e CI no GitHub Actions. Vários reproduzem recursos que já construí em produção.

#### IA e agentes

- **[agente-atendimento](https://github.com/Laissa-neves/agente-atendimento)**<br>O atendente pergunta em linguagem natural e o agente consulta clientes e faturas, gera segunda via e abre chamados por meio de ferramentas. Loop escrito à mão, 30 casos de evals e métricas de tokens, custo e latência.<br><sub>Node.js · TypeScript · Express · SDK da Anthropic · Zod</sub>
- **[mcp-assinaturas](https://github.com/Laissa-neves/mcp-assinaturas)**<br>Servidor MCP com as ferramentas do mesmo sistema de assinaturas, em stdio e HTTP, com token por perfil, permissão por ferramenta e auditoria de cada chamada.<br><sub>Node.js · TypeScript · SDK do MCP · Express · Zod</sub>
- **[painel-monitoramento-midia](https://github.com/Laissa-neves/painel-monitoramento-midia)** · [ver online](https://painel-monitoramento-midia.vercel.app)<br>Clipping de notícias para várias empresas, cada uma com a própria marca, em português, inglês e espanhol. Chat e resumos que citam as notícias de origem (RAG), exportação em PDF e Excel e 22 casos de evals.<br><sub>Next.js 16 · React 19 · TypeScript · Tailwind · TanStack Query · React Hook Form + Zod</sub>

#### Front-end

- **[formularios-dinamicos](https://github.com/Laissa-neves/formularios-dinamicos)** · [ver online](https://formularios-dinamicos-laissa.vercel.app)<br>Formulários desenhados a partir de um schema JSON, com a validação em Zod gerada do mesmo JSON em tempo de execução, editor visual com pré-visualização e uma IA que sugere valores e aponta respostas que não combinam.<br><sub>Next.js 16 · React 19 · TypeScript · React Hook Form + Zod · TanStack Query</sub>
- **[busca-cep](https://github.com/Laissa-neves/busca-cep)** · [ver online](https://busca-cep-laissa.vercel.app)<br>Consulta por CEP e busca pelo nome da rua, com a BrasilAPI de reserva quando o ViaCEP falha, cache, histórico, favoritos e cadastro de endereço que se preenche pelo CEP.<br><sub>React 19 · TypeScript · Vite · Tailwind · TanStack Query · React Hook Form + Zod</sub>

#### Back-end e integrações

- **[orcamento-impostos](https://github.com/Laissa-neves/orcamento-impostos)**<br>Orçamentos com o Simples Nacional calculado por anexo e faixa de receita, Fator R, alíquota efetiva e DAS estimado. PDF gerado na API e simulador de mudança de faixa.<br><sub>C# · ASP.NET Core (.NET 8) · EF Core · PostgreSQL · Next.js</sub>
- **[emissor-nfe](https://github.com/Laissa-neves/emissor-nfe)**<br>Emite NF-e a partir de um pedido em JSON. Gera o XML, assina com certificado A1, valida contra os schemas oficiais, envia à SEFAZ em homologação e gera o DANFE em PDF.<br><sub>Node.js · TypeScript · xml-crypto · node-forge · PDFKit</sub>
- **[whatsapp-mensageria](https://github.com/Laissa-neves/whatsapp-mensageria)**<br>Disparo em lote pela WhatsApp Cloud API com limite diário, webhook com assinatura validada e inbox em tempo real.<br><sub>Node.js · TypeScript · Express · Socket.io · PostgreSQL · Docker Compose</sub>
- **[esteira-documentos](https://github.com/Laissa-neves/esteira-documentos)**<br>PDFs em lote a partir de modelos com variáveis, com fila, prazo, novas tentativas, reenvio e registro de quem fez cada ação.<br><sub>Node.js · TypeScript · Express · PDFKit · PostgreSQL · Docker Compose</sub>

#### Dados, segurança e infraestrutura

- **[radar-lgpd](https://github.com/Laissa-neves/radar-lgpd)**<br>Encontra CPF, e-mail, telefone e endereço em texto, CSV e tabelas do banco, classifica o risco, anonimiza e recebe os pedidos do titular com prazo e trilha de auditoria.<br><sub>Next.js · Node.js · TypeScript · PostgreSQL</sub>
- **[deploy-vps-compose](https://github.com/Laissa-neves/deploy-vps-compose)**<br>Base para publicar uma aplicação Node.js em VPS, com HTTPS automático pelo Caddy, PostgreSQL, migrations, rotinas agendadas e deploy por GitHub Actions.<br><sub>Docker Compose · Caddy · PostgreSQL · GitHub Actions</sub>

<br clear="both">

<img src="https://raw.githubusercontent.com/Laissa-neves/Laissa-neves/output/snake.svg" alt="Snake animation" />

### Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/laissa-neves)
[![E-mail](https://img.shields.io/badge/E--mail-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:contato.laissaneves@gmail.com)
