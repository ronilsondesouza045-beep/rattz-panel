# Rattz Panel — FiveM | Private Edition

Página de divulgação do **Rattz Panel** com download direto do ZIP e instruções de instalação.
Site estático, pronto para **GitHub Pages** (pasta `docs/`).

## Publicar (GitHub Pages)

1. Crie um repositório **público** no GitHub — ex.: `rattz-panel`.
2. Na pasta `C:\Users\ronis\Rattz-Panel`, rode:

```bash
git init
git add -A
git commit -m "site + build v1.0"
git branch -M main
git remote add origin https://github.com/SEUUSUARIO/rattz-panel.git
git push -u origin main
```

3. No repositório: **Settings → Pages → Source: Deploy from a branch**
   → Branch `main` · Folder `/docs` → **Save**.
4. Em ~1 minuto o site fica em `https://SEUUSUARIO.github.io/rattz-panel/`.

O `.gitignore` já limita o repositório ao site (`docs/`) e a este README —
os executáveis soltos da pasta não sobem pro Git. O painel vai dentro de
`docs/download/Rattz-Panel.zip`.

## Estrutura

```
docs/
  index.html                 ← página completa (CSS/JS embutidos)
  .nojekyll                  ← desliga o Jekyll
  download/
    Rattz-Panel.zip          ← build atual (painel + Rattz-Min + .bat + LEIA-ME)
    Steam-SemKey.zip         ← Steam sem key (KeyAuth removido + LEIA-ME)
    Goat-SemKey.zip          ← Goat/Ratinho sem key (KeyAuth + anti-tamper + LEIA-ME)
README.md
.gitignore
```

## Atualizar a build

1. Regenere o ZIP com os arquivos novos (OneDrive.exe, Rattz-Min.exe, .bat, LEIA-ME.txt).
2. Substitua `docs/download/Rattz-Panel.zip`.
3. Atualize o tamanho no card de download no `index.html` (procure por `4,3 MB`) se mudar.
4. `git add -A && git commit -m "build vX" && git push`.

## Trocar o link de download (mirror / Releases)

O botão aponta para `download/Rattz-Panel.zip` (caminho relativo) em **3 lugares** no
`index.html` (nav, hero e card de download). Se o GitHub derrubar o binário do repo:

- Suba o ZIP em **Releases** (mesmo assim é hospedado pelo GitHub) ou num mirror
  (gofile, pixeldrain, mediafire) e troque as 3 ocorrências por essa URL.

## Segundo painel (Steam — grátis)

- Seção `#steam` no `docs/index.html` e item "Steam grátis" na nav.
- Download em `docs/download/Steam-SemKey.zip` (Steam.exe com o check de KeyAuth removido + LEIA-ME).
- O botão da seção aponta para `download/Steam-SemKey.zip`.
- Ao atualizar a build: substitua o ZIP, ajuste o chip de tamanho (5,9 MB) e commite.

## Terceiro painel (Goat / Ratinho Optimizer — grátis)

- Card `GOAT OPTIMIZER` no `docs/index.html`.
- Download em `docs/download/Goat-SemKey.zip` (Goat.exe sem key + anti-tamper de 45s neutralizado + LEIA-ME).
- O botão aponta para `download/Goat-SemKey.zip`.
- Build crackeada: sem garantia. O card tem aviso de falha e a política detalha os dois patches
  (branch de licença em `VA 0xADBD7` e watchdog em `VA 0x18D0E5`).
- Ao atualizar: substitua o ZIP, ajuste tamanho/hash no card e na tabela da política, e commite.

## Observações

- O ZIP tem ~4,3 MB — o GitHub aceita arquivo desse tamanho sem LFS.
- Repos com binários de game-cheat podem receber strike da moderação do GitHub.
  Se o repo cair, mantenha o site e mova o download para um mirror externo.
- Não commite caminhos pessoais (`C:\Users\ronis\...`) em texto na página —
  a página fala só dos nomes dos arquivos dentro do ZIP.

## v1.1 (2026-12-11)

- P?gina `docs/index.html` refeita: gate de pol?tica antes de entrar (localStorage), duas builds (Rattz Panel e Steam Menu), hash SHA-256 na p?gina, aba de pol?tica com o detalhe do crack e da verifica??o.
- Estrutura enxuta: s? `docs/index.html`, `docs/.nojekyll` e `docs/download/*.zip`.
- Gate ? client-side (n?o ? seguran?a). Para ver de novo: rodap? ? revogar acesso.
