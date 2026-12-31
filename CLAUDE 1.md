# Copiloto do Motorista de Aplicativo (diário de bordo + calculadora de corridas)

Contexto de projeto para o Claude Code. Responda em português do Brasil.
Dono do projeto: Eduardo Moraes (motorista de aplicativo em Ribeirão Preto, SP; usa Uber e 99). Ele conhece bem o uso real do app, mas está começando no desenvolvimento Android: explique decisões e prefira passos pequenos e testáveis.

## Ideia do produto

App Android que é, antes de tudo, um **diário de bordo do motorista**:

1. **Abertura do dia:** informa o km de saída; a calculadora de ganho é ligada.
2. **Durante o turno:** a calculadora lê cada oferta de corrida na tela (Uber, 99, inDrive) e mostra um **semáforo** (verde, amarelo, vermelho) com base nas faixas e nos custos que o motorista configurou. Todas as ofertas, aceitas ou recusadas, vão para o histórico.
3. **Despesas:** combustível, alimentação etc., digitadas ou por **foto do comprovante** (texto lido no aparelho; o motorista confere antes de salvar).
4. **Fechamento do dia:** informa o km final. O app mostra tempo trabalhado, km rodado, receita, despesas e lucro real.
5. **Histórico** de dias e de ofertas.

Diferencial: GigU e Rota Pro (referências) fazem bem a calculadora, mas, pelo que pesquisamos, nenhum registra quilometragem e despesas do dia como um diário.

## Referências analisadas

- **GigU:** Android; semáforo, lucro líquido (desde fev/2026), histórico de ofertas, aviso por voz, atalho para Maps/Street View, comunidade grande; Uber já contestou na Justiça e a decisão foi favorável à GigU.
- **Rota Pro** (FRM Tech): Android; Uber, 99 e inDrive; semáforo, custo real por km, filtros, print automático, menu flutuante, cobrança anual (menos de 10 reais por mês). Estrutura vista nas telas:
  - Início: Assinatura, Copiloto (sempre visível), Semáforo de Valores (por app), Câmera Secreta, Jornada (cronômetro por situação: offline, aguardando, buscando, embarque, em viagem).
  - Semáforo de Valores: estilo do cartão; apps monitorados; classificação por cor (faixas ruim/média/boa) para ganho por km, ganho por hora e nota do passageiro; ganhos mínimos (valor da viagem, lucro líquido mínimo, % de lucro); custo operacional (custo por km); limites de tempo e distância (embarque e total).
  - Custo operacional (assistente em 3 passos): custos fixos (carro/moto, passageiros/entregas, nome do veículo, diária e dias de aluguel, outros custos mensais) → combustível (tipo, preço por litro, consumo médio) → metas (km por dia e por mês, meta de lucro mensal, dias e horas trabalhados). Veículo financiado, alugado ou quitado.
  - Histórico: por período, filtro por app, abas todas/aceitas/recusadas, média por corrida/hora/km, cartão de cada corrida com lucro.
  - Melhores Horários: faixas de horário por R$/km.
  - Ferramentas: estilo do cartão, melhores horários, custo operacional, app de navegação, alertas da viagem, notificação por voz, mensagem personalizada, print automático, endereços de risco.

## Decisões de arquitetura

- **Android nativo, Kotlin**, UI em **Jetpack Compose**. Processamento **no aparelho**, sem depender de internet (decidir em menos de 1 segundo).
- **Leitura da tela:** `AccessibilityService`, somente leitura. **Overlay** com `WindowManager` (permissão de sobreposição) para o cartão do semáforo. `Foreground Service` com notificação.
- **Leitor por app:** um módulo Kotlin separado para Uber, 99 e inDrive (as telas mudam sem aviso; isolar e testar).
- **Motor de cálculo:** Kotlin puro, com testes automáticos (ganho por km e por hora, lucro líquido, cor do semáforo).
- **Dados:** Room (SQLite) para dias, despesas, ofertas, perfil do veículo, metas e contas; DataStore para configurações.
- **Comprovantes por foto:** CameraX + reconhecimento de texto no aparelho (por exemplo, ML Kit). Fotos ficam só no aparelho e podem ser apagadas.
- **Nuvem (opcional, depois do MVP):** conta, backup e assinatura; ferramenta a definir.

Componentes (12): cadastro de custos, diário do dia, despesas e comprovantes, serviço de acessibilidade, leitor por app, motor de cálculo, overlay, serviço em primeiro plano, banco local, configurações, telas do app, nuvem (opcional).

## Regras de produto (não negociáveis)

- O app **só lê a tela**. Nunca aceita corrida, nunca clica pelo motorista, não pede senha dos apps de corrida.
- Não guardar o texto bruto da tela; salvar só os campos extraídos da oferta.
- O app não sabe sozinho se a corrida foi aceita: reconhecer a tela de corrida em andamento e permitir que o motorista corrija o histórico à mão.
- Leitura de comprovante pode errar: sempre mostrar os campos para conferência e permitir digitação.

## Fases do produto

- **Fase 1 (MVP):** cadastro do veículo e dos custos (assistente em 3 passos); calculadora de ganho com semáforo e faixas configuráveis; abertura do dia; despesas; fechamento do dia com resumo; histórico.
- **Fase 2:** alertas (paradas, distância e tempo máximos, usuário iniciante), áreas de risco e endereços a evitar, atalho para Maps/Street View, aviso por voz, menu flutuante.
- **Fase 3:** meta diária e semanal, contas a pagar (aluguel, parcelas, IPVA, seguro), reserva de manutenção por km, melhores horários e regiões, km sem corrida (odômetro menos km das corridas).

## Ordem de desenvolvimento sugerida

1. Esqueleto do app (Compose + Room) e cadastro do veículo e dos custos.
2. **Protótipo do serviço de Acessibilidade lendo a oferta da Uber** (ponto mais arriscado; prova a ideia).
3. Diário do dia: abertura e fechamento com km, e resumo.
4. Despesas: primeiro digitadas, depois por foto.
5. Motor de cálculo, semáforo, overlay e configuração das faixas.
6. Leitores da 99 e da inDrive.
7. Histórico de dias e de ofertas (aceitas e recusadas).
8. Testes em aparelhos reais, aviso de Acessibilidade e declaração para a Play Store.

Sugestão: o motor de cálculo e a lógica do diário podem ser desenvolvidos e testados antes (e sem depender) da leitura de tela.

## Permissões, Play Store e jurídico

- Acessibilidade: o motorista ativa manualmente nas configurações do Android, depois de um aviso destacado dentro do app. A Play Store exige o formulário de declaração de uso da API de Acessibilidade para apps que não são ferramentas de acessibilidade; a aprovação não é garantida.
- Sobreposição de tela e câmera (esta só quando o motorista usar o recurso de foto).
- Não é necessária autorização da Uber, 99 ou inDrive para desenvolver, mas há risco de reação das plataformas (termos de uso). Não sou advogado: consultar um antes de lançar. LGPD: política de privacidade (localização, despesas, dados financeiros) e opção de apagar os dados.
- Android apenas: o iPhone não permite que um app leia a tela de outro.

## Pendências em aberto

- **Preço e modelo de cobrança:** decisão adiada pelo Eduardo; não implementar cobrança ainda.
- Ferramenta da nuvem (conta, backup, assinatura).
- Protótipo visual das telas do diário (abertura, despesas, fechamento).
- Juntar prints reais das ofertas da Uber, 99 e inDrive (ocultando nome e dados pessoais) para desenhar os leitores.

## Documentos de referência (claude.ai)

- Referências e MVP: https://claude.ai/code/artifact/ac9e34ad-aa17-437d-9943-edc460ff1229
- Arquitetura técnica: https://claude.ai/code/artifact/4a48c2cf-5d50-4798-acea-e15ffd3e2efd

## Gestor de frota (módulo `gestor`, já implementado)

- Motor de cálculo do diário em Kotlin puro: `gestor/src/main/kotlin/br/com/copiloto/gestor/` (testes: `gradle :gestor:test`).
- Fase de testes: o Eduardo manda os dados do dia pelo chat; lançar em `diario/lancamentos.csv` (formato em `diario/LEIA-ME.md`) e rodar `gradle :gestor:run --args="diario diario/relatorio.md"`.
- Contas explicadas em `docs/gestor-de-frota.md` (lucro de caixa × lucro real, consumo real por tanque cheio, ponto de equilíbrio, valor mínimo por km).
- Painel visual (dashboard): https://claude.ai/artifact/3QRUbw2Lrit1NExaz997WE (slug 137777c4-5c8d-44ed-8c5e-ac9cc081a697). `gradle :gestor:run` gera `diario/painel/{dias,apps,perfil}.json`; para atualizar o painel, subir esses JSON como arquivos do painel e trocar a `url` de cada fonte. A página fica em `diario/painel/index.html`.
- Pedido do Eduardo: ao concluir cada atualização do diário/painel, sempre terminar a resposta com o atalho do painel: https://claude.ai/artifact/3QRUbw2Lrit1NExaz997WE
- Meses fechados ficam em `diario/AAAA-MM/` (lançamentos, perfil, relatório e JSON do painel). `diario/lancamentos.csv` é sempre o mês corrente; começa com `TANQUE_CHEIO` do último tanque cheio do mês anterior.
- Dez/2026: devolução do HB20S da Movida prevista para 21/12. Audiência de 16/12: o carro próprio ainda não voltou; manter o perfil da Movida até ele confirmar outra coisa.
- 19/12/2026: o período da Movida já está pago (não lançar pagamento). Carro novo comprado: **Onix Plus 2025/2026**. Ao receber, ele manda o km inicial; aí criar perfil novo a partir dessa data.
  Custos mensais de referência (tela enviada por ele, base ~8.200 km/mês): combustível R$ 3.373,07 (R$ 0,41/km), financiamento R$ 2.724,00, depreciação R$ 880,00, manutenção R$ 822,70 (R$ 0,10/km), IPVA R$ 293,33, seguro R$ 180,00, limpeza R$ 150,00. Total R$ 8.423,10 (≈ R$ 383/dia em 22 dias).
  **Ajuste do Eduardo (19/12):** IPVA pago pela loja até jan/2028 (fora); depreciação fora do custo; + rastreador R$ 103/mês (parceria Atentiva); base de 9.000 km/mês.
  Perfil Onix a criar: fixos R$ 2.724 financiamento + R$ 290,25 seguro + R$ 150 limpeza + R$ 103 rastreador = R$ 3.267,25/mês (≈ R$ 148,51/dia em 22 dias); manutenção R$ 0,10/km; combustível medido pelos tanques (tela estima R$ 0,41/km).
  Seguro (atualizado 20/12): Yelum via Autocompara, vigência 19/12/2026 a 19/12/2027, R$ 3.483,00/ano em 10x R$ 348,30 (débito em conta); no lucro real entra R$ 3.483 ÷ 12 = R$ 290,25/mês. Franquia R$ 3.326. Parcelas (débito em conta): 29/12/2026 R$ 348,25; 29/01, 28/02, 29/03, 29/04, 29/05, 29/06, 29/07, 29/08/2027 R$ 348,31; 29/09/2027 R$ 348,30 (total R$ 3.483,03). Lançar DESPESA;SEGURO no dia do débito. Seguro APROVADO (apólice emitida, confirmado em 22/12). ATENÇÃO: proposta marcada "Motorista de aplicativo: Não" (alertado; ele precisa corrigir com a corretora).
  Custo total previsto ≈ R$ 7.857/mês (≈ R$ 357/dia; ≈ R$ 0,87/km). Objetivo dele: **R$ 7.000/mês de lucro real**, só segunda a sexta → meta do Onix ≈ R$ 675/dia de receita ((7.000 + 7.857) ÷ 22). Dez/2026: meta mantida em R$ 700/dia, a pedido (22 dias úteis trabalháveis).
- **Onix Plus a partir de segunda, 21/12/2026** (1.0 aspirado, câmbio manual; o HB20S era 1.0 turbo). Usar os custos do Onix a partir dessa data. Ele manda o km inicial do Onix; o odômetro é outro, então o consumo começa do zero no primeiro tanque cheio do Onix.
- **Alerta pedido:** quando o consumo medido do Onix mostrar melhora (custo de combustível por km abaixo dos R$ 0,41/km da tela), avisar o Eduardo e propor refazer meta e custos com a média real. Manter ele sempre atualizado da tendência.
- Atentiva: paga R$ 1,10/km de ida e volta e sempre reembolsa o pedágio. Ele tenta pegar corrida de app na volta (quase tudo vira lucro).
- **Modo coach (pedido em 19/12):** ao fechar cada dia, dar um retorno animado e direto: se o dia foi bom ou fraco, o que focar amanhã, e quanto falta para a meta. Trazer dicas práticas e novidades (apps, demanda, eventos) para a região de Ribeirão Preto quando houver. No chat de voz ele chama o assistente de "Maria" e se chama de "Du".
- **99 Plus (a partir do Onix, 21/12):** o Onix habilita 99 Plus (o HB20S rodava só 99 Pop; na Uber, X e Comfort). Só acompanhar se os ganhos da 99 sobem (pode ser efeito da Plus). Não separar Pop/Plus: continuar lançando tudo como `99`, a pedido. Base de comparação: 99 tinha ticket médio de R$ 17,19 em nov e R$ 16,85 em dez (até 18/12); Uber R$ 13,93 em nov e R$ 17,25 em dez.
- Reserva diária sugerida (22/12): guardar R$ 151,10 por dia trabalhado para os fixos (financiamento R$ 123,82 + seguro R$ 15,83 + limpeza R$ 6,82 + rastreador R$ 4,68, em 22 dias) + R$ 0,10/km de manutenção (~R$ 40/dia).
- **Pedido (22/12): em todo fechamento de dia, dizer quanto separar na reserva do carro** = R$ 151,10 (fixos ÷ 22 dias) + R$ 0,10 × km rodados no dia (manutenção). Ex.: 21/12, 555 km → R$ 151,10 + R$ 55,50 = R$ 206,65. Dizer se foi mais ou menos que o habitual (~R$ 190).
- **Pedido (23/12): resumo semanal da reserva toda segunda-feira.** Quando ele mandar o km inicial da segunda, abrir o dia e lembrar: "Du, hoje transfira R$ X para a conta da reserva", com a soma da reserva diária (R$ 151,10 + R$ 0,10 × km) de cada dia trabalhado da semana anterior (seg a dom), dia a dia. A Uber paga na segunda. Continuar informando a reserva diária em cada fechamento.
  Semana de 21 a 27/12 (até 23/12): 21/12 R$ 206,65; 22/12 R$ 179,35; 23/12 R$ 223,95.
- **Troca de óleo do Onix:** última em 19/11/2026 no km 56.106. Regra de fábrica: 10.000 km ou 12 meses. Como é uso severo (aplicativo), adotamos 5.000 km ou 6 meses: **próxima no km 61.106** (ou 19/05/2027). Avisar no fechamento do dia quando faltarem ~1.000 km e de novo com ~300 km; depois da troca, registrar o km e recalcular a próxima.
- **Financiamento do Onix (carnê Banco PAN, recebido 25/12):** 48 × R$ 2.723,04, vencimento dia 21; 1ª em 21/01/2027, última em 21/12/2030 (total R$ 130.705,92). Perfil atualizado (antes R$ 2.724,00). Reserva diária fixa passa a R$ 151,10 (2.723,04 + 348,25 seguro + 150 limpeza + 103 rastreador = 3.324,29 ÷ 22). O PDF do carnê NÃO foi salvo no repositório (tem dados pessoais). Lembrar do boleto alguns dias antes de cada dia 21.
- **Calendário de vencimentos:** `diario/vencimentos.md` (48 parcelas do financiamento, dia 21, e 10 do seguro, dia 29). Avisar o Du **2 dias antes** de cada vencimento (no fechamento do dia ou ao abrir o dia). Marcar [x] quando ele confirmar o pagamento. Forma de lembrete a combinar depois com ele.
- **Meta de janeiro/2027 (combinada em 27/12): R$ 720/dia**, seg a sex, alvo de **R$ 7.500 de lucro líquido/mês** (substitui os R$ 675 / R$ 7.000). Base: fixos R$ 3.266/mês, custo variável ~R$ 0,42/km, receita ~R$ 1,30/km → ~R$ 15.900/mês. Aplicar no 1º dia de janeiro (meta_receita_dia = 720,00 no perfil-onix.txt). Janeiro: o Du pediu para manter 22 dias de trabalho no mês ("vou rodar isso pelo menos"), mesmo com só 20 dias úteis seg-sex (1º/01 feriado): os 2 a mais serão sábados. R$ 720 × 22 = R$ 15.840 ≈ R$ 15.900.
- **Seguro 1/10 pago** (débito automático em 29/12, dinheiro separado em 28/12); lembrete agendado de 29/12 foi cancelado. Lançar `29/12/2026;DESPESA;SEGURO;348,25` ao abrir o dia 29. O seguro é débito automático: nos próximos meses, só lembrar de deixar o dinheiro na conta. O Du guarda o restante da reserva semanal em outra conta.
- **Oração (pedido de 28/12):** ao abrir o dia (quando ele mandar o km inicial), fazer uma oração curta pedindo proteção e bom trabalho; ao fechar o dia, uma oração de agradecimento. Em ambas, incluir agradecimento/pedido a **Nossa Senhora das Graças**, que o acompanha diariamente. Ele reza o terço de Nossa Senhora das Graças todos os dias: lembrar com carinho, sem cobrança. Tom: simples, sincero, em português.
- **Metas de jornada para janeiro/2027 (combinadas em 30/12):** teto de **13 a 14 horas** nos dias normais; depois de viagem longa (ex.: 17-18h como 30/12), **compensar** no dia seguinte começando mais tarde ou fazendo dia mais curto; **pelo menos 1 folga de verdade por semana** com a família. Referência: dezembro teve média de 11h09/dia em 19 dias (máx. 14h30); novembro 10h44 em 17 dias. Nos fechamentos, avisar com carinho quando passar do teto ou quando a semana não tiver folga. Ele pediu sinceridade ("puxa minha orelha").
