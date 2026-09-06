# Identidade do Cliente — LEI DO PROJETO (toda skill lê ANTES de gerar)

> Regra inegociável deste repositório. Vale acima de qualquer default de skill, de qualquer inferência a partir do nicho "solar" e de qualquer memória de projeto anterior. Se uma peça contrariar isto, a peça está errada — não a regra.

## Os três papéis, sem confusão

| Papel | Quem é | O que NÃO é |
|---|---|---|
| **Quem vende** | **Agência Regina Jugaad** | Não é a Jugaad Instalações Elétricas |
| **O produto** | **Sol Di9:1tal** | Não é instalação de painel solar |
| **Quem compra** | **O integrador solar** (empresa/profissional que vende e instala energia solar) | Não é dono de casa, não é consumidor final, não é "quem quer economizar na conta de luz" |

## Os dois negócios da Laurinha (registrado em 06/09/2026)

A **Agência Regina Jugaad** está em abertura: implementação de IA e marketing digital para integradores solares. A **Jugaad Instalações Elétricas** segue operando em paralelo, instalando energia solar residencial. **Não é sucessão: é operação dupla, e é deliberada.**

Isso muda o status da Jugaad Instalações neste projeto. Ela não é só lastro histórico — é **prova viva e presente**. A LP publicada afirma *"Eu não sou agência. Eu sou integradora"*, e essa frase só se sustenta enquanto a operação de instalação existir.

| Papel | Jugaad Instalações |
|---|---|
| **É** | a prova de que quem vende ainda instala; a fonte dos números (183 sistemas, 96 usinas no cockpit); o lugar onde o produto roda de verdade |
| **NÃO é** | a vendedora do Sol Di9:1tal; a marca da oferta; a remetente de peça de venda |

**Consequência para a copy:** pode e deve dizer que a fundadora instala hoje.

### O CNPJ é o mesmo (registrado em 06/09/2026)

A Agência Regina Jugaad é o **braço digital dentro do mesmo CNPJ** da instaladora — **Marves Jugaad Instalações Elétricas LTDA, CNPJ 31.544.259/0001-27**. Não são duas pessoas jurídicas.

Isso não enfraquece a distinção dos três papéis acima: ela é de **marca e de interlocutor**, não de registro. E tem duas consequências práticas:

- **O rodapé da LP assina como Marves Jugaad Instalações Elétricas, e está correto.** A razão social ser da instaladora reforça a tese de que quem vende ainda instala.
- **A frase "Eu não sou agência. Eu sou integradora" permanece na LP.** Ela fala de identidade diante do comprador, não de CNPJ. Com registro único ela fica mais verdadeira, não menos.

**Ponto de atenção fiscal:** se a NF for emitida como "promoção e vendas", o comprador que a ler vê descrito o serviço que a página diz não vender. Preferir descrição que bate com o entregue ("licenciamento e implantação de sistema de gestão"), conforme o CNAE permitir. Detalhe e alternativa no offerbook, Bloco 2.

## Por que isso é crítico

O nicho é solar, então o default de qualquer IA é falar com o **consumidor final** ("reduza sua conta de luz em 90%"). Está errado. O comprador aqui é **B2B**: um integrador solar que quer **mais clientes para o negócio dele**. A dor é de captação, previsibilidade de vendas e concorrência por preço — nunca a conta de luz do próprio integrador.

Se o avatar sair errado, todo o funil (copy, criativos, VSL, e-mail, WhatsApp, páginas) fala com o público errado e a verba de mídia queima.

## Consequências obrigatórias no Perfil do Projeto

Quando `/offerbook` ou qualquer skill gravar o Perfil, estes campos são fixos:

```
- Tipo de oferta: b2b
- Quem opera: agência
- Voz: marca            (voz da Agência Regina Jugaad, não da Laurinha pessoa física)
```

## Guard (regra dura)

É **PROIBIDO** em qualquer entregável deste projeto:

- Endereçar dono de casa, consumidor residencial ou "quem quer economizar na conta de luz".
- Usar a **Jugaad Instalações Elétricas** como vendedora, marca da oferta ou remetente. Ela aparece como **prova de operação presente** (183 sistemas instalados, 96 usinas monitoradas, operação ativa em Campinas/Jundiaí) — nunca como quem vende o Sol Di9:1tal.
- Escrever o nome do produto de outra forma que não **Sol Di9:1tal** (grafia literal, com os dois-pontos e o `9:1`).
- Prometer economia na conta de luz como benefício da oferta. O benefício é **mais vendas para o integrador**.

## Checagem antes de entregar

Toda skill, antes de fechar um entregável, responde:

1. Quem é o "você" do texto? Tem que ser o **integrador solar**.
2. Quem assina? Tem que ser a **Agência Regina Jugaad**.
3. O que está sendo vendido? Tem que ser o **Sol Di9:1tal**.

Qualquer "não" → corrige antes de entregar.
