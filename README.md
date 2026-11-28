# open-account

Descrição do processo de abertura de conta bancária de depósito em Angola, tal como a lei e o regulador exigem hoje aos bancos. Existe para estudar BPM e BPMN sobre um processo real e regulado, com a base legal de cada passo à vista.

**Data de referência:** 28 de Novembro de 2026.

## O que está aqui

| Pasta | Conteúdo |
|---|---|
| `docs/01-base-legal.md` | Os diplomas que mandam no processo, o que cada um determina e o seu estado |
| `docs/02-processo.md` | O processo passo a passo, com quem faz, base legal e se o passo é exigido por norma ou é prática habitual |
| `docs/03-variantes.md` | O que muda conforme o canal e o tipo de cliente |
| `docs/04-notas-bpmn.md` | Como o modelo foi desenhado e exercícios para evoluir |
| `docs/05-pontos-a-confirmar.md` | Dúvidas e remissões que não consegui fechar com as fontes consultadas |
| `bpmn/abertura-de-conta.bpmn` | Modelo BPMN 2.0, abre no bpmn.io ou no Camunda Modeler |

## Âmbito

Dentro: abertura de conta de depósito à ordem por pessoas singulares e colectivas, com ou sem presença física, desde o pedido até à conta activa e ao arquivo do dossiê.

Fora, de propósito: movimentação, extractos, contas dormentes, encerramento, contas de moeda electrónica e contas entre bancos. Aparecem só como vizinhos na base legal.

## Como ler

O diploma central é o **Aviso n.º 1/23 do BNA**, de 30 de Janeiro de 2023. As regras de identificação e diligência vêm da **Lei n.º 5/20** sobre branqueamento de capitais, que foi alterada em 2024 e em Agosto de 2026. Cada passo do processo diz de onde vem.

Cada passo leva uma etiqueta:

- **N**: exigido por norma
- **P**: prática habitual dos bancos, que a norma não impõe

Separar as duas coisas é parte do exercício. Um processo regulado não é só o que a lei pede, e convém saber o que se pode mudar sem mexer na conformidade.

## Aviso

Isto é material de estudo, não aconselhamento jurídico. O texto que vale é o do *Diário da República*. Algumas leituras estão marcadas como a confirmar em `docs/05-pontos-a-confirmar.md`. Quem for aplicar isto num banco deve validar com Compliance e com o jurídico.

## Fontes

- Aviso n.º 1/23 do BNA, *Diário da República*, I Série, n.º 20, de 30 de Janeiro de 2023
- Lei n.º 5/20, de 27 de Janeiro, e as alterações das Leis n.º 11/24 e n.º 8/26
- Lei n.º 7/26, de 19 de Agosto de 2026, regime do beneficiário efectivo
- Consulta aos textos em lex.ao e angolex.com, e a notas de escritórios de advogados sobre as alterações recentes
