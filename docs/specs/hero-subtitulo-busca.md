# Spec: palavras de busca no h1 da Home

Pedido do dono (2026-12-02): o h1 "Cuidado de verdade, confiança desde o primeiro banho." não diz o que a loja é nem onde fica. O Google recomenda que o título principal da página tenha as palavras que as pessoas usam para buscar. Resolver com um subtítulo "bem sutil e pequeno", sem afetar o layout.

## Escopo
Dentro do próprio `<h1>`, depois da frase atual, um `<span class="h1-sub">Pet shop, banho e tosa e veterinário em BH</span>` em bloco, pequeno (0,8 rem), na fonte do corpo e na cor secundária. A frase grande não muda.

## Critérios de aceite
1. O h1 contém "Pet shop, banho e tosa e veterinário em BH" (o `check-site` confere).
2. Visualmente discreto: bem menor que a frase, cor secundária, sem negrito pesado.
3. CLS da Home ≤ 0,05 no Lighthouse celular. No celular, o botão do WhatsApp continua visível sem rolar.
4. Acessibilidade 100 e SEO 100.
