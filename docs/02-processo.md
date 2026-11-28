# O processo de abertura de conta

Um cliente quer abrir uma conta de depósito à ordem. O banco só a activa depois de o conhecer, de o ter informado por escrito, de ter celebrado o contrato e de ter recebido os fundos iniciais pelo caminho que a norma permite. Tudo isto fica arquivado.

## Quem entra

| Papel | O que faz |
|---|---|
| Cliente | Pede a abertura, preenche a ficha, entrega documentos, assina. Pode ser pessoa singular, o representante legal de um menor ou de uma pessoa colectiva |
| Banco, balcão e operações | Recolhe, verifica, informa, celebra, abre e arquiva |
| Compliance | Rastreia PEP e sanções, identifica o beneficiário efectivo, classifica o risco, decide a diligência reforçada |
| Órgão de gestão | Autoriza a relação quando o cliente é PEP. Aparece dentro da diligência reforçada |

## Visão geral

```mermaid
flowchart TD
    A([Cliente decide abrir conta]) --> T1[Solicitar abertura e escolher canal]
    T1 --> T2[Preencher ficha de cliente e entregar documentos]
    T2 --> T3[Verificar identidade e documentos]
    T3 --> G1{Identidade comprovada?}
    G1 -- Não --> R1[Recusar abertura e registar fundamentação]
    R1 --> F2([Abertura recusada])
    G1 -- Sim --> T4[Rastrear PEP e sanções, identificar beneficiário efectivo, classificar risco]
    T4 --> G2{Diligência reforçada?}
    G2 -- Sim --> T5[Aplicar diligência reforçada]
    T5 --> G3{Aprovada?}
    G3 -- Não --> R1
    G3 -- Sim --> T6
    G2 -- Não --> T6[Disponibilizar condições gerais e particulares e ficha técnica, arquivar prova]
    T6 --> T7[Assinar ficha e contrato]
    T7 --> T8[Celebrar contrato de abertura de conta]
    T8 --> G4{Abertura só à distância?}
    G4 -- Sim --> T9[Validar entrega inicial de fundos]
    T9 --> G5{Fundos aceites?}
    G5 -- Não --> F3([Abertura não concluída])
    G5 -- Sim --> T10
    G4 -- Não --> T10[Criar e activar conta]
    T10 --> T11[Arquivar dossiê e conservar 10 anos]
    T11 --> F1([Conta aberta e activa])
```

## Passos

**N** = exigido por norma. **P** = prática habitual, a norma não impõe.

| Id | Passo | Quem | Base | Tipo |
|---|---|---|---|---|
| T1 | Solicitar abertura e escolher o canal: presencial, à distância ou através de entidade terceira com competência legal ou contratual | Cliente | Aviso 1/23, art. 3.º n.º 4 a 6 | N |
| T2 | Preencher a ficha de cliente com os campos mínimos do Anexo I e entregar os documentos do perfil. A ficha inclui o motivo da abertura | Cliente | Aviso 1/23, art. 4.º n.º 1 e Anexo I | N |
| T3 | Verificar a identidade do cliente, dos representantes e a validade dos documentos, antes de estabelecer a relação | Banco | Lei 5/20, art. 11.º e 12.º; Aviso 1/23, Anexo I, ponto I.4 | N |
| G1 | Identidade comprovada? Se a dúvida sobre a identidade não se resolve, o banco recusa as operações | Banco | Aviso 1/23, Anexo I, ponto I.4; Lei 5/20, art. 15.º | N |
| R1 | Recusar a abertura e registar a fundamentação. Havendo suspeita de crime, há comunicações legais a fazer, fora deste modelo | Banco | Lei 5/20, art. 15.º | N |
| T4 | Rastrear PEP e sanções, identificar o beneficiário efectivo com fontes credíveis, e classificar o risco do cliente | Compliance | Lei 5/20, art. 11.º e 14.º; Lei 11/24, art. 12.º-A | N |
| G2 | Diligência reforçada necessária? Obrigatória com PEP e em relações à distância. Também quando o risco o exige | Compliance | Lei 5/20, art. 14.º | N |
| T5 | Aplicar a diligência reforçada: origem do património e dos fundos, autorização do órgão de gestão se o cliente for PEP, monitorização reforçada | Compliance | Lei 5/20, art. 14.º | N |
| G3 | Aprovada? Se não, vai para a recusa | Compliance | Lei 5/20, art. 14.º e 15.º | N |
| T6 | Disponibilizar um exemplar das condições gerais e particulares e a ficha técnica informativa, e arquivar a prova da disponibilização. Tem de acontecer antes da abertura | Banco | Aviso 1/23, art. 5.º | N |
| T7 | Assinar a ficha e o contrato. Se o cliente não sabe ou não pode assinar, usam-se meios biométricos | Cliente | Aviso 1/23, art. 4.º n.º 2 e 3 | N |
| T8 | Celebrar o contrato de abertura de conta, que é a ficha de cliente mais as condições gerais e, quando aplicável, as particulares | Banco | Aviso 1/23, art. 2.º g) | N |
| G4 | Abertura só à distância? | Banco | Aviso 1/23, art. 3.º n.º 5 | N |
| T9 | Validar a entrega inicial de fundos: transferência que identifique o ordenante, a partir de conta num banco que aplique diligência. Se o ordenante for outra pessoa, exige-se justificação credível | Banco | Aviso 1/23, art. 4.º n.º 4 e art. 3.º n.º 7 | N, ver nota |
| G5 | Fundos aceites? | Banco | Aviso 1/23, art. 4.º n.º 4 | N |
| T10 | Criar a conta, atribuir número e IBAN e activá-la. Antes da verificação não há movimentos nem instrumentos de pagamento | Banco | Lei 5/20, art. 12.º (limite). A criação e a activação em si são organização do banco | P |
| T11 | Arquivar o dossiê com os documentos de identificação e diligência, as provas e as decisões, em formato que permita acesso rápido às autoridades. Conservar pelo menos 10 anos | Banco | Lei 5/20, art. 16.º; Aviso 1/23, Anexo I, ponto I.3 | N |

**Nota sobre T9.** A redacção do artigo 3.º n.º 7 remete para "o número anterior", que trata da abertura por entidades terceiras, não da entrega de fundos. Há mais de uma leitura possível. Ver `05-pontos-a-confirmar.md`.

## Resultados possíveis

| Fim | Quando |
|---|---|
| Conta aberta e activa | Percurso completo |
| Abertura recusada | Identidade não comprovada, ou diligência reforçada não aprovada |
| Abertura não concluída | Fundos iniciais não aceites |

## O que não está no modelo

Conta aberta por entidade terceira, abertura de contas de menores e de pessoas colectivas têm campos e documentos próprios, que mudam os passos T2 e T4 mas não a estrutura. Ver `03-variantes.md`.
