# Assistente financeiro no WhatsApp

Projeto pessoal de Kauan Emilio Castilho Pessanha. A pessoa manda um gasto ou uma receita em linguagem natural pelo WhatsApp, em texto, áudio ou foto de comprovante. O n8n interpreta a mensagem com um modelo de linguagem, grava no Supabase e responde com a confirmação ou o resumo.

## Como funciona

1. A Evolution API entrega a mensagem ao webhook do n8n.
2. O Postgres procura o telefone em `usuarios`. Se não houver linha, o fluxo cria uma.
3. O fluxo separa texto, áudio e imagem. O texto entra numa fila do Redis e passa por um nó Wait (`amount` 10) para juntar mensagens seguidas. O áudio é transcrito e a foto do comprovante é lida pelo Gemini (`gemini-2.5-flash`).
4. Um agente classifica a intenção em registro, consulta ou correção.
5. No registro, outro agente extrai tipo, valor, categoria e data. A consulta lê transações, gastos fixos e views. A correção atualiza ou apaga um lançamento e grava um log.
6. O Redis é o lugar previsto para o estado da conversa entre uma pergunta e a resposta seguinte. Os agentes de separação e de registro também usam a memória de janela do n8n.
7. A resposta volta pela Evolution API. Um painel no Lovable era a visualização. O endereço do painel não está neste repositório.

## Arquitetura

```mermaid
flowchart TD
  WA[WhatsApp] --> EVO[Evolution API]
  EVO --> WH[Webhook n8n]
  WH --> U{usuario já existe?}
  U -->|sim| CAMPOS[Campos da mensagem]
  U -->|não| NOVO[Postgres cria usuarios]
  NOVO --> CAMPOS
  CAMPOS --> REDIS[Redis: contexto e fila]
  REDIS --> MIDIA{texto, áudio ou imagem}
  MIDIA -->|texto| FILA[Fila no Redis e espera]
  MIDIA -->|áudio| AUDIO[Gemini transcreve]
  MIDIA -->|imagem| IMG[Gemini lê o comprovante]
  FILA --> SEP[Agente separador]
  AUDIO --> SEP
  IMG --> SEP
  SEP -->|registro| REG[Agente de registro]
  SEP -->|consulta| CON[Agente de consulta]
  SEP -->|correção| COR[Agente de correção]
  REG --> DB[(Supabase / Postgres)]
  CON --> DB
  COR --> DB
  DB --> RESP[Resposta pela Evolution API]
  RESP --> WA
  DB -.-> PAINEL[Painel web]
```

## Stack

- n8n, 78 nós, com o nó comunitário `n8n-nodes-evolution-api`
- Evolution API, na entrada e na resposta do WhatsApp
- Google Gemini 2.5 Flash, na transcrição, na leitura de imagem e nos agentes
- Supabase (PostgreSQL): `usuarios`, `transacoes`, `categorias`, `gastos_fixos`, `logs_acoes` e views de resumo
- Redis, na fila de texto e no contexto da conversa
- Lovable, no painel, fora deste repositório

## Arquivos

- `workflow/assistente_financeiro.json`: fluxo para importar. Cada credencial fica só com o nome. O id é um placeholder (`PLACEHOLDER_EVOLUTION`, `PLACEHOLDER_GEMINI`, `PLACEHOLDER_POSTGRES`, `PLACEHOLDER_SUPABASE`, `PLACEHOLDER_REDIS`).
- `sql/schema.sql`: tabelas, views, RLS e trigger. O arquivo é reconstruído; o cabeçalho diz o que foi observado e o que é sugestão.
- `env.example`: variáveis vazias. Copie para `.env` na sua máquina. O n8n não lê esse arquivo. Os mesmos dados entram nas credenciais da interface.

## Como importar e rodar

1. No SQL Editor do Supabase, leia o cabeçalho de `sql/schema.sql` e rode o script num banco vazio.
2. Suba um Redis, uma instância da Evolution API e uma chave do Gemini.
3. Copie `env.example` para `.env` e preencha. No n8n, crie as credenciais com estes nomes:
   - `Evolution account`
   - `Google Gemini(PaLM) Api account`
   - `Postgres account`
   - `Supabase account`
   - `Redis account`
4. Instale o nó comunitário `n8n-nodes-evolution-api`.
5. Importe `workflow/assistente_financeiro.json`.
6. Associe de novo cada nó que ficar sem credencial.
7. Nos nós da Evolution que declaram instância, o nome é `minha-instancia`. Troque pelo nome da sua instância.
8. Na Evolution, aponte o webhook para `POST https://<seu-n8n>/webhook/webhook`.
9. Ative o fluxo e teste com uma frase como `Gastei 20 reais no café hoje`.

## Limites

- Projeto pessoal, sem métricas de uso medidas.
- `sql/schema.sql` foi inferido do fluxo. O SQL do banco não estava no export.
- O separador também aceita a intenção "Análises Preditivas", e o switch não tem ramo para ela.
- Vários nós de envio da Evolution estão com texto fixo (`chat id`, `mensagem`, `Erro`). O envio que usa o número e o texto calculados é a confirmação de registro (`Enviar texto1`).
- O ramo de texto compara o campo `tipo` com `text`. No export, `tipo` recebe o mimetype da imagem (`image/jpeg`). O áudio lê outro formato de payload (`payload._data`).
- O agente de registro tem uma tool que insere em `transacoes`, e o fluxo insere de novo quando o status volta `completo`.
- O nó `Salvar Contexto` contém um trecho de outro fluxo (WAHA), com o id de credencial trocado por `PLACEHOLDER_WAHA`. O Redis Set desse caminho grava `=`.
- As queries das views interpolam `usuario_id` no SQL.
- Se a credencial do Supabase for a service role, o RLS não se aplica a esse caminho.
- Não há testes automatizados. O painel Lovable não está neste repositório.

## Uso de IA

Em execução, o fluxo chama o Google Gemini para transcrever áudio, ler comprovante e conduzir os agentes de classificação, registro, consulta e correção. Os prompts estão no JSON.

O export não separa o que foi escrito à mão do que teve apoio de um modelo na montagem do fluxo. Essa divisão fica com o autor.

`sql/schema.sql` não saiu do banco: foi reconstruído das tabelas, colunas e views citadas nos nós. A retirada dos identificadores de credencial e da instância n8n, neste repositório, foi feita com apoio de IA.
