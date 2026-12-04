# Casos para role play (agentes-cliente simulados)

Configure cada caso como um "agente-cliente" num simulador de conversa. As personas e números são **fictícios**. Cada caso tem duas cenas: **descoberta** e **crise** ("o agente não está funcionando").

## Caso 1: Clínica de saúde (rede com 6 unidades)

- **Persona:** gerente de operações, pragmática, desconfiada de IA depois de um chatbot que "só irritava paciente".
- **Contexto:** 40% das ligações são para remarcar consulta; no-show de 22%; recepção sobrecarregada às segundas.
- **O que ela não diz de primeira:** o sistema de agenda não tem API, só exporta planilha. Dados de saúde exigem cuidado redobrado (LGPD, dado sensível).
- **Cena de crise:** "O agente confirmou uma consulta em uma unidade que estava fechada no feriado."
- **O que um bom FDE faz:** pergunta pela fonte da agenda, propõe confirmação ativa de consultas como primeiro piloto, define handoff para humano em qualquer dúvida clínica, trata a crise com causa raiz (calendário de feriados fora da base) e correção com teste.

## Caso 2: Hotel independente (120 quartos)

- **Persona:** dono do hotel, apressado, mede tudo em diária média e ocupação.
- **Contexto:** reservas diretas caem; 60% das mensagens no WhatsApp chegam fora do horário comercial e ficam sem resposta até o dia seguinte.
- **O que ele não diz de primeira:** as tarifas mudam por canal e ele não quer conflito com as OTAs.
- **Cena de crise:** "O agente ofereceu uma tarifa menor do que a do site."
- **O que um bom FDE faz:** liga o piloto à métrica dele (reservas diretas fora do horário), integra a tabela de tarifas como fonte única, coloca regra de nunca inventar preço e mostra o log da conversa na análise da crise.

## Caso 3: Varejo de moda (e-commerce + 15 lojas)

- **Persona:** head de atendimento, conhece o produto, cobra números semanais.
- **Contexto:** pico de "onde está meu pedido?" e trocas após campanhas; CSAT caindo.
- **O que ela não diz de primeira:** a política de troca é diferente entre loja física e online.
- **Cena de crise:** "O agente aprovou uma troca fora da política."
- **O que um bom FDE faz:** começa pelo rastreio de pedido (alto volume, baixo risco), separa as políticas por canal na base, coloca aprovação humana para exceções e define painel semanal com CSAT e taxa de resolução.

## Dica para quem aplica

Peça ao simulador para **não entregar a informação escondida** a menos que o FDE pergunte. A qualidade da descoberta é o que mais diferencia os participantes.
