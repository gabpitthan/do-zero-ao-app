# Fundação — decisões da base pronta

## O que é este projeto

Um **curso** que ensina quem nunca programou a ter o próprio **SaaS por
assinatura** no ar, vendendo e faturando.

O aluno não toma decisões técnicas. Elas já vêm tomadas, testadas em SaaS reais
em produção, e o **Jarvis** (o método que governa a IA) toma as que surgirem
durante a construção. O aluno decide **o produto**: o problema, as telas, o
preço e para quem vender.

Este documento é a lista dessas decisões. Ele é escrito para a IA seguir e
para o aluno entender. A regra é uma só: **a base decide, a IA executa, o aluno
foca no negócio.**

Status: **v0, decisões tomadas, implementação ainda não começou.**

---

## 1. Para quem

- **Aluno:** pessoa que nunca programou.
- **Produto do aluno:** SaaS por assinatura.
- **Consequência:** a cobrança faz parte do núcleo, porque sem assinatura não
  existe SaaS. Erros, mensagens e explicações são em português simples. As
  proteções são fortes, porque o aluno não percebe quando a IA faz algo
  perigoso.

## 2. Stack e arquitetura

| Camada | Decisão | Por quê |
|---|---|---|
| Linguagem | TypeScript em tudo | Um idioma só para o aluno e a IA; tipos pegam erro antes do usuário |
| API | NestJS + Fastify | Módulos com estrutura fixa: a IA copia o padrão em vez de inventar |
| Banco | PostgreSQL 16 + Prisma | Padrão de mercado; migrations versionadas |
| Filas | Redis + BullMQ | E-mails, webhooks de pagamento e tarefas agendadas com nova tentativa automática |
| Front-end | React + Vite + Tailwind + shadcn/ui | É a combinação que as IAs mais conhecem e mais acertam |
| Contrato | OpenAPI gerado pela API → tipos no front-end | Front-end e API nunca divergem em silêncio |
| Ambiente | Windows com WSL2 (Ubuntu); macOS e Linux com o mesmo fluxo | O aluno aprende Linux uma vez e usa o mesmo na VPS |

**Estrutura:** monorepo com `apps/api` e `apps/web`. Um único `npm run dev` na
raiz sobe banco, fila, API e front-end.

**Como uma funcionalidade nasce:** cada funcionalidade é um módulo isolado
(`apps/api/src/<funcionalidade>/` + `apps/web/src/features/<funcionalidade>/`).
A base traz um **módulo de exemplo completo** (tela, API, banco, testes). A IA
sempre parte dele. Não se inventa uma estrutura nova.

## 3. Autenticação e contas

- Cadastro e login com e-mail e senha (**argon2id**), confirmação de e-mail e
  recuperação de senha.
- Sessão: access token JWT de 15 min + **refresh token rotativo** em cookie
  HttpOnly/Secure/SameSite. Se um token revogado for reutilizado, todas as
  sessões daquela família caem.
- Login com Google, ativado só se as credenciais forem configuradas.
- **Todo usuário pertence a uma conta** (a "empresa" do cliente). A assinatura
  é da conta. Papéis: `dono` e `membro`, com convite por e-mail.
- **Isolamento entre contas em duas camadas:** filtro automático na aplicação
  + **RLS no Postgres**. Se a IA esquecer o filtro, o banco ainda bloqueia.
  É a proteção mais importante para um aluno que não sabe revisar código.

## 4. Segurança

Já vem ativo: helmet, CORS só para o domínio do app, limite de requisições
(mais rígido no login), validação de toda entrada, segredos verificados ao
iniciar (o app não sobe com segredo faltando ou fraco), logs sem senha/token,
registro de auditoria para ações sensíveis e `npm audit` no CI.

**Zonas protegidas:** autenticação, cobrança, isolamento entre contas e
configuração de segurança. A IA não altera essas zonas como efeito colateral
de outra tarefa: só com pedido explícito, explicando o risco em português e
com testes passando.

## 5. Dados

- Migrations do Prisma, sempre versionadas; nunca se edita o banco à mão.
- Seed com dados de demonstração para desenvolver.
- Produção: backup diário automático com retenção e **restauração testada**.
  Backup que nunca foi restaurado não conta.

## 6. Front-end

**Telas prontas:** landing page de venda, cadastro/login/recuperação,
onboarding, painel vazio pronto para a funcionalidade do aluno, planos e
checkout, gerenciar assinatura, configurações da conta e membros, e admin.

Design system único (tokens de cor, tipografia e componentes). Tema claro e
escuro. Mobile-first. A IA usa os componentes existentes antes de criar novos.

## 7. Cobrança e serviços

- **Assinaturas no núcleo:** planos, período de teste, checkout, webhooks
  idempotentes, bloqueio por inadimplência e portal do cliente.
- O gateway fica atrás de uma interface única (`ProvedorDePagamento`), com
  **um gateway padrão já implementado**. _A definir: qual gateway (ver
  pendências)._
- **E-mail transacional** no núcleo (confirmação, recuperação, convite,
  cobrança), com provedor configurável e visualização local em
  desenvolvimento.
- **Opcional:** upload de arquivos (S3 compatível) e notificações push.

## 8. Qualidade

O que bloqueia uma entrega, verificado no CI do GitHub:

- testes unitários e de integração passando;
- **teste ponta a ponta (Playwright)** dos fluxos que dão dinheiro: cadastro,
  login, assinar, cancelar;
- cobertura de **85% no código novo**;
- lint, checagem de tipos, complexidade máxima por função e nenhuma dependência
  circular.

A IA só diz "pronto" depois de mostrar a funcionalidade rodando de verdade,
não apenas os testes passando.

## 9. Deploy e operação

- VPS Ubuntu LTS. O curso ensina contratar, acessar por SSH e proteger
  (firewall, usuário sem root, chave SSH).
- Docker Compose de produção + **Caddy** (HTTPS automático).
- Deploy por um comando: constrói, aplica as migrations, sobe a versão nova,
  confere a saúde do app e **volta sozinho** para a anterior se falhar.
- Health check, logs com rotação, backups e alerta se o app cair.

## 10. Metodologia: o Jarvis do aluno

- **Jarvis enxuto** (poucas páginas, não 78 KB): as regras deste documento + as
  zonas protegidas + "provar antes de dizer pronto".
- **A IA decide o técnico e pergunta só o que é de produto e negócio.**
- Comandos iguais em Claude Code, Codex e Gemini: `/ideia`, `/especificar`,
  `/planejar`, `/construir`, `/revisar`, `/publicar` e `/status`.
- O progresso fica em `.app/` dentro do projeto do aluno, para ele parar e
  continuar quando quiser.

---

## Pendências (decisões de negócio, não técnicas)

1. **Gateway de pagamento padrão:** qual você já usa nos seus SaaS, e se
   Pix recorrente é obrigatório para o público.
