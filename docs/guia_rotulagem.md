# Guia de rotulagem

Regras para dar **uma categoria** a cada avaliação. O mesmo guia vale para quem rotula o teste, para a revisão do treino e, mais tarde, para o pedido feito ao LLM. Se duas pessoas seguirem este guia, devem chegar ao mesmo rótulo.

## Quais avaliações entram

- Nota 1 ou 2.
- Comentário com pelo menos 3 palavras.
- Cada avaliação conta uma vez (sem `review_id` repetido).

## Uma categoria por avaliação

Cada avaliação recebe **uma única categoria: o problema principal**, ou seja, o que motivou a reclamação.

Quando o comentário fala de dois problemas, vale o que o cliente apresenta como principal. Se não der para saber, vale o **primeiro mencionado**.

## As 7 categorias

| Categoria | Quando usar | Exemplos (da leitura da etapa 1) |
|---|---|---|
| `entrega` | O pedido não chegou, atrasou ou teve problema no caminho: rastreio parado, "consta entregue" sem ter chegado, retirada obrigatória nos Correios, entrega em partes. | "Ainda não recebi meu produto"; "Passou dos dias previstos"; "paguei frete para entregar em casa e tive que buscar no correio" |
| `incompleto` | Chegou parte do pedido: faltou item, unidade ou peça. | "Comprei 3 luminárias, recebi apenas uma"; "veio faltando o fundo de uma gaveta" |
| `produto_errado` | Chegou um produto diferente do pedido em algo **objetivo**: outro item, modelo, cor, tamanho, número ou especificação. | "Solicitei Toner CB436A e recebi CB435A"; "pedi rosa e veio preta"; "comprei 250 m e recebi 100 m" |
| `defeito` | O produto chegou quebrado, danificado ou sem funcionar, ou quebrou logo no primeiro uso normal. | "Recebi meu produto totalmente quebrado"; "quebrou no 1º uso"; "começou a rachar já na montagem" |
| `qualidade` | Chegou o produto certo e funcionando, mas pior do que o esperado ou do que o anúncio sugeria: material fraco, aparência diferente, tamanho que decepciona, falsificação. | "Produto de péssima qualidade, não parece nada com a foto"; "Muito fina"; "a película não é de gel" |
| `cancelamento` | O problema é o cancelamento, o estorno ou a cobrança: pedido cancelado pela loja, produto indisponível depois da compra, cobrança após cancelar, dinheiro não devolvido. | "Cancelou meu pedido sem aviso"; "depois de 30 dias informaram que o produto não estava disponível"; "cancelei e a parcela aparece na fatura" |
| `outro` | Não há um problema identificável nas categorias acima: reclamação só de atendimento, comentário vago, elogio com nota baixa, nota fiscal. | "Isso é uma falta de respeito"; "Parabéns para toda equipe"; "Ainda não emitiu nota fiscal" |

## Casos difíceis

1. **`produto_errado` ou `qualidade`?** Pergunte: *dá para provar com a nota fiscal ou com a especificação do anúncio?*
   - Sim (outro código, outra cor, outro tamanho, outra capacidade): `produto_errado`.
   - Não, é uma impressão (parece feminino, parece usado, material fino): `qualidade`.
2. **`defeito` ou `qualidade`?** Pergunte: *o produto funciona?*
   - Não funciona, chegou quebrado ou quebrou no primeiro uso normal: `defeito`.
   - Funciona, mas é ruim: `qualidade`.
3. **Pedido de reembolso ou troca.** Rotule a **causa**, não a solução pedida.
   - "Não recebi, quero reembolso": `entrega`.
   - "Veio quebrado, quero trocar": `defeito`.
   - Só é `cancelamento` quando o problema é o próprio cancelamento ou o dinheiro.
4. **Atendimento.** "Mandei e-mail e ninguém respondeu" quase sempre vem junto com outro problema. Rotule o outro problema. Só é `outro` quando o atendimento é a única queixa.
5. **"Veio só um" ou "veio outro"?**
   - Faltou parte do que foi pedido: `incompleto`.
   - Chegou a quantidade certa, mas de outro item: `produto_errado`.
6. **Embalagem danificada.** Se o produto também chegou danificado: `defeito`. Se o produto está bom e a queixa é só a embalagem: `outro`.
7. **Elogio com nota 1 ou 2.** "Entregou no prazo", "Parabéns": `outro`. Não tente adivinhar o problema.

## Na planilha

| Coluna | O que vai |
|---|---|
| `review_id` | identificador da avaliação (já preenchido) |
| `texto` | título e comentário (já preenchido) |
| `categoria` | uma das 7 categorias, escrita exatamente como na tabela |
| `duvida` | marque `x` quando ficar em dúvida entre duas categorias |
| `obs` | opcional: a outra categoria considerada ou o motivo da dúvida |

As linhas marcadas com dúvida ajudam a melhorar este guia e entram na análise de erros.
