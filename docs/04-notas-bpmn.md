# Notas sobre o modelo BPMN

O ficheiro `bpmn/abertura-de-conta.bpmn` descreve o caminho principal do processo. Abre-se no [bpmn.io](https://bpmn.io) ou no Camunda Modeler. Não é executável: serve para estudar, por isso `isExecutable="false"`.

## Como está desenhado

- **Um pool, três lanes**: Cliente, Banco (balcão e operações) e Compliance. As lanes mostram quem responde por cada passo.
- **Tarefas genéricas**, sem tipo (utilizador, serviço, regra). Distinguir isso fica como exercício.
- **Gateways exclusivos** para cada decisão com saída única: identidade, diligência reforçada, aprovação, canal e fundos. Todas as saídas têm rótulo.
- **Três fins diferentes**: conta aberta, abertura recusada e abertura não concluída. Um fim por resultado de negócio, para o resultado se ler no diagrama.
- **Documentação em cada tarefa**, com a base legal e a etiqueta `[N]` ou `[P]`. No Camunda Modeler vê-se no painel de propriedades.
- **Duas entradas na mesma tarefa** (T6, T10 e R1) sem gateway de junção. É válido em BPMN e deixa o diagrama mais curto, mas há quem prefira o gateway de junção explícito. Experimenta as duas formas.

## Escolhas que podias discutir

1. **A recusa é um caminho, não uma excepção.** A norma obriga a recusar quando a identidade não se esclarece, por isso está no fluxo normal e não como evento de erro.
2. **A diligência reforçada aparece como uma só tarefa.** Na prática é um conjunto de actividades, com autorização do órgão de gestão quando há PEP. Dava um subprocesso.
3. **A ordem entre assinatura e fundos** segue o Aviso, que exige a entrega de fundos à distância, mas não diz se é antes ou depois da celebração. O modelo põe os fundos depois, por ser o desenho habitual.
4. **A conta só é activada no fim.** É a leitura prudente do artigo 12.º da Lei 5/20: sem movimentos nem instrumentos de pagamento antes de verificada a identidade.

## Exercícios para evoluir

1. **Tipar as tarefas.** T1, T2 e T7 são de utilizador. T3, T4 e T9 misturam trabalho humano e automático. T10 e T11 são de serviço.
2. **Transformar G2 numa tarefa de regra.** A classificação de risco e a decisão de diligência reforçada são o candidato clássico a DMN, com PEP, canal, país e tipo de cliente como entradas.
3. **Abrir a diligência reforçada num subprocesso** com a recolha de origem de fundos, a autorização do órgão de gestão e a decisão.
4. **Separar em colaboração com mais pools.** O cliente e o banco como pools distintos, com fluxos de mensagem entre eles. Mostra melhor onde o processo espera pelo cliente.
5. **Acrescentar temporizadores.** Um pedido que fica parado à espera de documentos devia caducar. Evento de fronteira com temporizador em T2.
6. **Modelar o rework.** Documentos ilegíveis ou incompletos voltam ao cliente em vez de irem logo para a recusa. Acrescenta um laço entre T3 e T2.
7. **Variante de entidade terceira.** Acrescenta a verificação da competência atribuída por lei ou por contrato.
8. **Medir.** Escolhe três indicadores, por exemplo tempo de ciclo, taxa de recusa e percentagem de diligência reforçada, e marca em que pontos do diagrama os recolhias.

## Fora do modelo, de propósito

- Comunicação à Unidade de Informação Financeira quando há suspeita
- Actualização periódica dos dados e reavaliação do risco
- Tudo o que acontece depois de a conta estar aberta
