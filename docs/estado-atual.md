# Estado atual do site (dezembro de 2026)

Ponto de partida para quem chega ao projeto, gente ou agente. As regras de trabalho estão no `CLAUDE.md`. Aqui ficam o estado, as decisões já tomadas pelo dono e o que está pendente. Atualize este arquivo no mesmo PR que mudar algum destes pontos.

## No ar
- **Domínio:** `www.pointdog.com.br` servido pela Vercel desde 2026-12-02. O DNS está na Vercel (Registro.br delega para `ns1/ns2.vercel-dns.com`). `pointdog.com.br` e `point-dog-site.vercel.app` redirecionam (308) para o `www`.
- **Search Console:** propriedade de domínio `pointdog.com.br`, verificada por um registro TXT no DNS da Vercel. **Não apague esse TXT.** O sitemap já foi enviado.
- **Perfil da Empresa (Google):** 4 fichas verificadas, todas com o site `https://www.pointdog.com.br/`. O Horto tem as categorias Pet Shop (principal), Pet groomer e Veterinarian.
- **Lighthouse (celular, Home):** 97 a 99 de desempenho e 100 em acessibilidade, boas práticas e SEO. O LCP fica perto de 2,5 s (é a imagem de capa do vídeo do topo).

## Dados das unidades (fonte: Perfil da Empresa no Google)
| Unidade | Seg a sex | Sáb | Nota | Avaliações (dez/2026) |
|---|---|---|---|---|
| Horto (Unidade Completa) | 8h às 18h | 8h às 13h | 4,8 | 567 |
| Pitangui | 8h às 19h | 8h às 14h | 4,7 | 100 |
| São Roque | 8h30 às 19h | 8h30 às 14h | 5,0 | 77 |
| Formosa | 8h às 18h | 8h às 12h | 5,0 | 23 |

Domingo fechado em todas. Os links de avaliação e os Place IDs estão em `docs/specs/avaliacoes-horarios-google.md`, e o `scripts/check-site.mjs` trava esses valores.

## Decisões do dono (não reabrir sem ele)
- Tema claro, com o laranja da logo. Sem verde como cor principal e sem emoji.
- **PetLove** é aceito só na clínica veterinária, não em banho e tosa.
- Escrever **"Desde 1998"**, nunca "26 anos".
- CEP do Horto: 31030-072.
- **Depoimentos:** só avaliações reais de 5 estrelas do Google, com nome público e unidade (`docs/specs/depoimentos-reais.md`).
- Resumo das avaliações: "4,8 · mais de 760 avaliações". Sem AggregateRating nem Review no JSON-LD.
- O selo "Seu pet tratado como família" do hero fica.
- **Favicon provisório:** o recorte dos cachorrinhos da logo sobre fundo branco, até existir um ícone oficial.
- Não há e-mail no domínio.

## Pendências
**Dependem do dono:**
- Frases sem base: confirmar ou reescrever "A escolha nº 1 do bairro", "Preços Justos", "Produtos Premium", "pioneiros no agendamento automático", "toalhas esterilizadas individualmente", "Vacinação importada" e o título "Excelência e carinho em cada detalhe" (Serviços).
- Serviços de Pitangui, São Roque e Formosa. Hoje nenhum texto pode atribuir serviço a elas; pelas fichas do Google, são produtos, pedidos pelo WhatsApp e entregas.
- Rótulo dos dois telefones do Horto e qual número é WhatsApp em cada unidade e serviço.
- Horário especial de fim de ano nas fichas do Google.
- **Bing Places:** importar as 4 fichas do Google (o login é do dono).
- Ícone oficial da marca, se houver.

**Técnicas (PR pequeno cada uma, com spec):**
- Priorizar o carregamento da imagem de capa do vídeo do topo, para o LCP no celular ficar abaixo de 2,5 s.
- Gerar versões menores das imagens (economia de 40 a 140 KB).
- Diferenciar os títulos da Home e de Serviços, que hoje disputam as mesmas buscas.
- Ideias maiores, como páginas por unidade e por serviço: `docs/melhorias-site.md`.

## Armadilhas
- **Quebra de linha:** os arquivos usam CRLF. Edite sem reformatar o arquivo inteiro e confira com `git diff --stat`. Em scripts Python, use `newline=''`. Evite `sed -i`, que pode converter para LF.
- **PRs que mexem no `check-site.mjs` ou no fim do `css/style.css` costumam conflitar entre si.** Resolva mantendo os dois lados.
- **Prévias da Vercel:** pedem login, então o Lighthouse não alcança. Meça servindo localmente (`npx --yes http-server -p 8124 -c-1 .`).
- **Git Bash:** `vercel api /v9/...` exige `export MSYS_NO_PATHCONV=1`. O `vercel dns add` da linha de comando dá "no permissions" neste domínio; use o painel da Vercel (Domains > pointdog.com.br > DNS Records).
- **Conta Google da loja:** no Chrome do dono, a conta da loja é a `/u/6/` (Search Console e Perfil da Empresa), e não a conta padrão.
- **PNGs soltos na raiz:** não versionar. Nunca use `git add -A`.
