# Modelo de Negócio — Agente de Atendimento via WhatsApp

> Fase atual: **Agência de implementação** (serviço sob encomenda). Evoluir para SaaS depois de validar o playbook com os primeiros clientes.

## 1. Proposta de valor

Um agente de IA que atende o WhatsApp Business de pequenas e médias empresas: responde dúvidas frequentes, triagem inicial do cliente, e escala para um humano quando o caso exige. O cliente contratante reduz tempo de resposta (de horas para segundos), atende fora do horário comercial, e libera a equipe humana para os casos que realmente precisam de atenção.

**Dor que resolve**: negócios pequenos perdem vendas e reputação porque demoram para responder no WhatsApp, ou porque o dono/atendente único vira gargalo.

## 2. Segmento de clientes (ICP inicial)

Pequenas e médias empresas que:
- Recebem um volume relevante de mensagens repetitivas no WhatsApp (dúvidas de horário, preço, localização, status de pedido, etc.)
- Não têm — ou não querem manter — uma equipe dedicada de atendimento
- Já usam o WhatsApp como canal principal de contato com o cliente

Bons candidatos para os primeiros contratos: clínicas, escritórios de serviços, e-commerces pequenos, imobiliárias, academias — qualquer negócio com fluxo de perguntas repetitivas e dono acessível para fechar contrato diretamente.

## 3. Modelo de receita

Cobrança em duas partes, típica de agência:

| Item | O que cobre | Faixa sugerida (BRL) |
|---|---|---|
| **Setup (taxa única)** | Configuração da conta Meta Business, verificação, desenho dos fluxos de atendimento, prompt/persona do agente, integração e testes | R$ 1.500 – R$ 5.000 |
| **Mensalidade** | Manutenção, ajustes de prompt, monitoramento, custos de infraestrutura, suporte | R$ 300 – R$ 900/mês, por faixa de volume de conversas |

A mensalidade deve ser escalonada por volume (ex: até 500 conversas/mês, até 2.000, acima disso) porque o custo variável (API da Meta + tokens do Claude) cresce com o volume — repassar isso evita que um cliente grande vire prejuízo.

**Por que setup + mensalidade, e não só mensalidade**: o setup cobre o trabalho não-recorrente (que é o mais caro no início, quando você ainda não tem playbook) e sinaliza compromisso do cliente. A mensalidade garante receita recorrente e cobre o custo variável contínuo.

## 4. Estrutura de custos

- **API do WhatsApp (Meta Cloud API)**: gratuita até um volume mensal de conversas iniciadas pela empresa/serviço; acima disso, cobrança por conversa (categoria "service", "marketing", "utility" têm preços diferentes). É o custo mais previsível porque escala com uso real do cliente.
- **API da Claude (Anthropic)**: custo por token, proporcional ao volume de mensagens e ao tamanho do histórico de conversa mantido no contexto.
- **Hospedagem**: servidor para rodar o webhook (pode começar em uma VM pequena ou serverless — custo baixo no início, um único servidor atende vários clientes).
- **Seu tempo**: implementação inicial (setup) e manutenção (ajustes de prompt, resolução de casos de borda) — é o principal custo variável na fase de agência, por isso o setup fee precisa cobrir isso.

## 5. Canais de aquisição

Na fase de agência, vendas diretas funcionam melhor que marketing em escala:
- Indicação de clientes satisfeitos (o canal mais barato e mais confiável nesse estágio)
- Prospecção direta em grupos/redes de donos de pequenos negócios locais
- Demonstração ao vivo (mostrar o bot respondendo em tempo real converte melhor que qualquer material escrito)

## 6. Métricas-chave para acompanhar

- Número de clientes ativos e churn mensal
- Conversas atendidas pelo bot vs. escaladas para humano (mede a eficácia real do agente)
- Tempo médio de resposta antes e depois (é o número que justifica o preço para o próximo cliente)
- Custo variável por cliente (Meta + Claude) vs. mensalidade cobrada — margem por cliente

## 7. Compliance e riscos

- **Verificação de negócio na Meta**: obrigatória por cliente para usar a Cloud API oficial — é um passo manual no onboarding, precisa entrar no prazo prometido ao cliente.
- **Opt-in do usuário final**: o cliente final (quem manda mensagem) precisa ter iniciado o contato ou consentido — não se pode fazer disparo em massa sem opt-in, sob risco de banimento do número.
- **Dados sensíveis**: se o agente lida com dados de saúde, financeiros etc., isso muda os requisitos de retenção e pode exigir cláusulas contratuais específicas com o cliente (LGPD).

## 8. Roadmap de evolução (Agência → SaaS)

1. **Fase 1 (agora)**: 3-5 clientes via implementação sob encomenda. Objetivo: aprender quais fluxos de conversa se repetem entre clientes diferentes.
2. **Fase 2**: extrair os fluxos comuns em templates configuráveis (painel simples), reduzindo o tempo de setup por cliente novo.
3. **Fase 3**: self-service — cliente novo se cadastra, conecta o número dele, configura o agente por um painel, sem você precisar implementar manualmente. Nesse ponto o negócio vira SaaS de fato.

A base técnica (ver `README.md`) já é construída pensando em múltiplos clientes desde o início, para que essa transição não exija reescrever tudo.
