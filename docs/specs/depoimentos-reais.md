# Spec: depoimentos reais do Google no lugar dos de exemplo

Pedido do dono (2026-12-02): "Troque por depoimentos reais 5 estrelas". Os depoimentos de exemplo (Ana Clara, Ricardo Mendes, Fernanda Costa, Carlos Eduardo e dois "Cliente Point Dog") não eram avaliações reais e apareciam ao lado das notas reais do Google.

## Fonte
Lidos no Perfil da Empresa (conta da loja, Business Profile Manager > Reviews) em 2026-12-02, nas 50 avaliações mais recentes. Só entram avaliações de **5 estrelas**, conferidas pela contagem de estrelas preenchidas, e só as que têm texto. O nome é o que o Google mostra publicamente. O texto é citado como está, com a grafia original, sem emoji (o site não usa emoji) e sem a tradução automática.

| Unidade | Nome | Texto |
|---|---|---|
| Horto | Ana Paula Soares Feres Veloso | Point Dog é excelente! A mais de 20 anos levo meus cãezinhos para tomar banho lá. São super carinhos e o serviço é primoroso. Meus animaizinhos ficam felizes e já se sentem em casa qdo chegam lá. |
| Horto | Lauriana Vasco Oliveira | Gostei muito do atendimento da veterinária Carla e dos funcionários, todos muito atenciosos. |
| Pitangui | Milanna Galvão | Excelente atendimento! O Roberto é sempre muito atencioso, educado e prestativo, faz toda a diferença. A loja está sempre limpa, organizada e muito agradável. Dá para perceber o carinho e o cuidado com os clientes e com os animais. Recomendo! |
| São Roque | Ana Clara | Agradeço o cuidado e o carinho de sempre da Lindsay com a minha cachorrinha Mia, só levo ela aí! Confio muito. |
| Horto | Zaninha Carla | Point Dog super recomendo , a nossa pet ama estar lá todas as sextas feiras no banho. Atendimento muito bom. |
| Pitangui | Aylson Swerts | Melhor local para atendimento de seu pet. Estou com eles a 18 anos. So alegrias. |

Formosa não tinha avaliação 5 estrelas com texto entre as 50 mais recentes, então fica sem depoimento. Nada foi inventado para completar.

## Escopo
- `index.html`: os 4 primeiros da tabela (Horto banho, Horto veterinária, Pitangui, São Roque).
- `avaliacoes.html`: os 6 da tabela.
- Cada card: 5 estrelas, texto entre aspas, nome, e "Unidade X · Google".
- `scripts/check-site.mjs`: proíbe os nomes de exemplo antigos e exige que cada depoimento traga a unidade e "Google".

## Fora do escopo
Mudar o visual dos cards, carregar as avaliações automaticamente do Google, AggregateRating/Review no JSON-LD (decisão anterior: não usar).

## Critérios de aceite
1. Nenhum dos nomes ou textos de exemplo sobra em nenhum `.html`.
2. Textos e nomes iguais à tabela, caractere por caractere (exceto o emoji removido).
3. Cada card mostra a unidade e que a avaliação é do Google.
4. Sem emoji no HTML. CI verde. Lighthouse de acessibilidade continua em 100 na Home e em Avaliações.
5. Em 375 px nada estoura a largura.
