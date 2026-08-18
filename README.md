# Bot/Agente de Atendimento via WhatsApp

Agente de IA (Claude) que atende clientes via WhatsApp Business Cloud API — MVP técnico para a fase de agência descrita em [`BUSINESS_MODEL.md`](./BUSINESS_MODEL.md).

## Como funciona

1. O cliente manda mensagem no WhatsApp.
2. A Meta Cloud API envia um webhook para `POST /webhook`.
3. O servidor busca o histórico da conversa, chama a Claude API com o prompt do agente (`src/agent/prompts.ts`), e envia a resposta de volta pela Cloud API.

Ver `BUSINESS_MODEL.md` para o modelo de negócio (agência → SaaS) e as decisões de precificação.

## Setup

### 1. Pré-requisitos
- Conta no [Meta Business Manager](https://business.facebook.com/) com um app configurado para WhatsApp Cloud API (número de teste ou número verificado do cliente).
- Chave de API da Anthropic ([console.anthropic.com](https://console.anthropic.com)).
- Node.js 18+.

### 2. Instalar dependências

```sh
npm install
```

### 3. Configurar variáveis de ambiente

Copie `.env.example` para `.env` e preencha:

```sh
cp .env.example .env
```

- `WHATSAPP_TOKEN`: token de acesso temporário ou permanente do app Meta.
- `WHATSAPP_PHONE_NUMBER_ID`: ID do número de telefone configurado no WhatsApp Manager.
- `WHATSAPP_VERIFY_TOKEN`: string qualquer que você escolhe — usada para validar o webhook na Meta.
- `ANTHROPIC_API_KEY`: chave da API da Claude.

### 4. Rodar em desenvolvimento

```sh
npm run dev
```

### 5. Expor o servidor publicamente (para testes)

A Meta precisa alcançar seu webhook publicamente. Em desenvolvimento, use algo como `ngrok`:

```sh
ngrok http 3000
```

Configure a URL do ngrok + `/webhook` no painel da Meta ("Webhooks" do app), junto com o mesmo valor de `WHATSAPP_VERIFY_TOKEN`.

## Limitações do MVP (a resolver antes de produção)

- **Histórico de conversa em memória** (`src/conversation/store.ts`) — perde-se ao reiniciar o servidor. Trocar por SQLite/Postgres antes de rodar com clientes reais.
- **Um único prompt/persona** (`src/agent/prompts.ts`) — hoje serve para validar o fluxo com um cliente; precisa virar configurável por cliente antes de escalar para vários.
- **Sem multi-tenancy** — hoje o servidor atende um único número/cliente por deploy (modelo de agência). Extrair `config.whatsapp` para um registro por cliente é o primeiro passo rumo ao SaaS.
- **Sem retry/rate-limit handling** explícito nas chamadas à Cloud API ou à Claude API.

## Estrutura

```
src/
  config.ts              variáveis de ambiente
  server.ts              entrypoint Express
  whatsapp/
    client.ts             envio de mensagens (Cloud API)
    webhook.ts             recebimento + verificação do webhook
  agent/
    prompts.ts             prompt do agente
    claude.ts               chamada à API da Claude
  conversation/
    store.ts                 histórico de conversa em memória
```
