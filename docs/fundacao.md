# Fundação — decisões da base pronta

Este documento registra, bloco a bloco, as decisões da **base pronta** do
do-zero-ao-app: o "app virgem" que já vem com autenticação, arquitetura,
segurança e decisões resolvidas, para o aluno criar só as funcionalidades
do próprio produto.

Status: **em definição.**

## 1. Para quem e que tipo de app ✅

**Aluno:** pessoa que **nunca programou**.

**Tipo de app:** **SaaS por assinatura**: o cliente do aluno paga mensalmente
para usar o app. O app da série de conteúdo também é um SaaS, e por isso ele é
o caso típico que a base precisa atender melhor.

**O que isso exige da base:**

- **Mínimo de instalação.** Cada ferramenta a mais é um ponto onde o aluno
  trava antes de começar.
- **Complexidade escondida, controle preservado.** O aluno não precisa
  entender a sessão segura; a IA precisa saber que ela não se mexe.
- **Português simples** em erros, mensagens, documentos e explicações da IA.
- **Difícil de quebrar.** Regras de proteção fortes, porque o aluno não vai
  perceber quando a IA fizer algo perigoso.
- **Cobrança é parte do núcleo**, não módulo opcional: sem assinatura não
  existe SaaS.

## 2. Stack e arquitetura

_Em discussão._

**Decidido:**

- **Stack provada em produção:** NestJS + Fastify + Prisma + PostgreSQL na API,
  React + Vite no front-end, Docker Compose para serviços.
- **O aluno instala tudo na própria máquina**, ensinado passo a passo, e aprende
  a configurar a própria VPS. Instalar e configurar faz parte do que se ensina,
  não é algo a esconder.
- Consequência: a base precisa de **guias de instalação por sistema
  operacional** e de uma verificação automática do ambiente (`dza doutor`) que
  diga em português o que falta e como resolver.

**Em aberto:** API e web separadas ou uma aplicação só; sistema operacional de
referência para o aluno.

## 3. Autenticação e contas
## 4. Segurança
## 5. Dados
## 6. Front-end
## 7. Módulos opcionais
## 8. Qualidade
## 9. Deploy e operação
## 10. Metodologia de uso
