# Spec: redirecionar point-dog-site.vercel.app para o domínio

Pedido do dono (2026-12-02). Hoje `https://point-dog-site.vercel.app/` responde 200 com o site inteiro, uma cópia do `www.pointdog.com.br`. O canonical já evita punição, mas o certo é existir um só endereço.

## Escopo
Regra `redirects` no `vercel.json`: qualquer caminho no host `point-dog-site.vercel.app` vai, com 308 (permanente), para o mesmo caminho em `https://www.pointdog.com.br`.

## Fora do escopo
As URLs de prévia dos PRs (`point-dog-site-git-...vercel.app` e as de cada deploy) continuam funcionando, porque o dono precisa delas para conferir antes do merge. Elas já são protegidas por login.

## Critérios de aceite
1. Depois do merge, `curl -I https://point-dog-site.vercel.app/servicos.html` responde 308 com `Location: https://www.pointdog.com.br/servicos.html`.
2. `https://www.pointdog.com.br/` continua respondendo 200, sem laço de redirecionamento.
3. A prévia do PR continua abrindo.
