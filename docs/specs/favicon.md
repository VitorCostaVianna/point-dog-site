# Spec: favicon quadrado com os cachorrinhos da logo

Pedido do dono (2026-12-02), a partir do print do resultado no Google, que mostra uma mão vermelha no lugar da logo.

## Problema
As páginas apontavam o ícone para `assets/img/logo-pointdog.webp`, que tem 273×139. O Google só usa favicon **quadrado** (mínimo 48×48, múltiplo de 48), então ignorava esse e mantinha o ícone antigo. Também não existia `/favicon.ico`.

## Decisão do dono
Por enquanto, recortar só o desenho dos dois cachorrinhos da logo atual, sobre fundo branco. Fundo laranja não serve, porque os cachorros são laranja. Se depois houver um ícone oficial, ele substitui este.

## Escopo
- `favicon.ico` na raiz (16, 32 e 48 px), `assets/icons/icon-192.png` e `assets/icons/apple-touch-icon.png` (180 px), todos gerados do mesmo recorte (cabeças, caixa 88,19 a 186,77 da logo, centralizadas num quadrado branco).
- Nas 6 páginas, as duas tags antigas viram três: `icon` .ico 48, `icon` png 192 e `apple-touch-icon`, com caminhos absolutos.
- `check-site` confere os arquivos, as tags e proíbe a logo larga como ícone.

## Critérios de aceite
1. `https://www.pointdog.com.br/favicon.ico` responde 200 depois do merge.
2. As 6 páginas têm as 3 tags e nenhuma aponta para a logo larga.
3. O ícone fica reconhecível em 16 e 32 px (dois cachorrinhos laranja).
4. CI verde e Lighthouse sem regressão.

O Google troca o ícone no resultado só quando ler o site de novo, em dias ou semanas.
