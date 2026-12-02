# Spec: avaliações e horários de cada unidade, conforme o Google

Pedido do dono (2026-12-02): pôr os links "Avaliar no Google" de cada unidade, trocar o "Fecha às" pelo horário completo de cada unidade (o que está no Perfil da Empresa no Google) e atualizar as avaliações do jeito que passe mais confiança ao cliente.

## Fonte dos dados (lida no Perfil da Empresa, conta da loja, em 2026-12-02)

| Unidade | Seg a sex | Sábado | Domingo | Nota | Avaliações | Link para avaliar | Place ID |
|---|---|---|---|---|---|---|---|
| Horto | 8h às 18h | 8h às 13h | fechado | 4,8 | 567 | https://g.page/r/Cc3KYBn0K1L6EBM/review | ChIJMTdioSSapgARzcpgGfQrUvo |
| Pitangui | 8h às 19h | 8h às 14h | fechado | 4,7 | 100 | https://g.page/r/CbvIVyhblIaCEBM/review | ChIJ3VB2WiOapgARu8hXKFuUhoI |
| São Roque | 8h30 às 19h | 8h30 às 14h | fechado | 5,0 | 77 | https://g.page/r/CW9MeiDZQW_vEBM/review | ChIJC8K5vziapgARb0x6INlBb-8 |
| Formosa | 8h às 18h | 8h às 12h | fechado | 5,0 | 23 | https://g.page/r/CaHtM2QM0WlPEBM/review | ChIJMwgHWx6bpgARoe0zZAzRaU8 |

Total: 767 avaliações. Média ponderada (4,8×567 + 4,7×100 + 5×77 + 5×23) / 767 = 4,81, que se escreve **4,8**. Os quatro links de avaliação foram testados e cada um abre a tela de avaliação com o Place ID da unidade certa.

## Decisões
- **Credibilidade:** número verificável e com origem. Mostrar a nota e o total de cada unidade, com um link para ver as avaliações no Google (a própria ficha, pelo Place ID) e outro para avaliar. No topo, "4,8 de 5 no Google · mais de 760 avaliações nas 4 unidades". O "mais de" continua verdadeiro conforme as avaliações crescem. Uma nota curta diz de quando são os números ("Números do Google em dezembro de 2026").
- Decimal em pt-BR ("4,8", não "4.8").
- Os depoimentos de exemplo continuam (decisão do dono de 2026-11-24). Este PR não mexe neles.
- Links para a ficha usam a forma oficial do Maps: `https://www.google.com/maps/search/?api=1&query=<nome>&query_place_id=<Place ID>`. Isso vale também para os botões "Ver no Mapa" de Contato, que hoje fazem uma busca por texto.
- O JSON-LD dos 4 `PetStore` ganha `openingHoursSpecification` com os mesmos horários. Continua **sem** AggregateRating ou Review (decisão anterior).

## Escopo
1. `avaliacoes.html`: título e descrição (meta e og) com "4,8" e "mais de 760". Linha do topo igual. Cards por unidade com a nota, o total, "Ver avaliações no Google" (Place ID) e "Avaliar esta unidade" (g.page), mais a nota de data.
2. `index.html`: o h2 da seção de avaliações passa a "4,8 no Google · mais de 760 avaliações", o link de baixo vira "Ver avaliações de cada unidade →", e os cards de unidade trocam "Fecha às" pelo horário completo.
3. `contato.html`: horário completo em cada unidade, com domingo fechado; "Ver no Mapa" com Place ID; JSON-LD com `openingHoursSpecification`.
4. `scripts/check-site.mjs`: checar horários (Home e Contato), os 4 links de avaliação, os 4 Place IDs, a ausência de "532" e de "4.8", e o `openingHoursSpecification`.

## Fora do escopo
Trocar os depoimentos, página por unidade, horário especial de feriado, AggregateRating, mudanças visuais além do necessário para os dados novos.

## Critérios de aceite (o revisor verifica cada um)
1. Horários exatamente iguais à tabela acima, nas 4 unidades da Home e de Contato, e no JSON-LD (`opens`/`closes` em HH:MM e `dayOfWeek` correto). Domingo aparece como fechado em Contato.
2. Os 4 links "Avaliar" são exatamente os da tabela, ficam no card da unidade certa e abrem em nova aba (`target="_blank" rel="noopener"`).
3. Os links "Ver avaliações" e "Ver no Mapa" usam o Place ID certo de cada unidade.
4. Nenhum "532" ou "4.8" sobra no site. Nota e total por unidade iguais à tabela. O total aparece como "mais de 760".
5. Cada link tem nome acessível que diz a unidade (texto visível ou `aria-label`), e a nota não depende só de estrelas (texto "4,8 de 5").
6. Em 375 px nada estoura a largura e os cards continuam legíveis; o CTA do WhatsApp continua igual.
7. Nenhum emoji, nenhum verde, nenhuma frase vaga nova.
8. CI verde (htmlhint + check-site). Lighthouse da Home e de Avaliações no celular emulado: acessibilidade 100, SEO 100, CLS ≤ 0,05.
