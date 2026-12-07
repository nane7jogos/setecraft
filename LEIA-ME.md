# SeteCraft

Jogo de construção, aventura e sobrevivência em ilhas de blocos, feito por Marilane Fernandes (Nane7jogos).

Endereço: https://nane7jogos.github.io/setecraft/

## Arquivos

| Arquivo | Para que serve |
|---|---|
| index.html | O jogo inteiro |
| manifest.json | Nome, ícone e tela cheia quando instalado no celular |
| sw.js | Faz o jogo abrir rápido e funcionar sem internet |
| icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png | Ícones do app |
| privacidade.html | Política de privacidade (necessária para a Play Store) |

## Publicar no GitHub (conta Nane7jogos)

1. Crie um repositório chamado `setecraft`, marcado como Public: https://github.com/new
2. Na página do repositório, toque em "uploading an existing file" e envie os 9 arquivos da pasta (sem a pasta em volta). Toque em Commit changes.
3. Settings → Pages → Branch: main, pasta /(root) → Save.
4. Em 1 ou 2 minutos o jogo fica em https://nane7jogos.github.io/setecraft/

## Modo online

Já vem ligado. Usa o mesmo banco do Firebase do Quick Duel, numa área separada (rooms/sete-SALA), então não precisa configurar nada. Cada pessoa escreve o nome, escolhe a cor e entra com o mesmo código de sala.

## Instalar como app no celular

Abra o link no Chrome → menu ⋮ → Instalar app (ou Adicionar à tela inicial).

## Play Store

Igual ao Quick Duel: no pwabuilder.com, cole https://nane7jogos.github.io/setecraft/ e gere o pacote Android. Política de privacidade: https://nane7jogos.github.io/setecraft/privacidade.html

## Atualizar o jogo

Envie o index.html novo pelo Add file → Upload files (substitui o antigo).

## Versões

- v23 (07/12/2026): manifesto com orientation "any" — o ícone que aparece nos apps recentes é o do próprio jogo, não o do Chrome (mesma correção do Racha Nitro).
- v24 (07/12/2026): tempo do jogo a pedido da Marilane — o dia dura 7 minutos e a noite dura 7 minutos (antes: dia 2min30s, noite 1min20s).
- v25 (07/12/2026): botão 🍖 Comer na tela do jogo, ao lado da mochila — toca e come a melhor comida da mochila, sem precisar abrir a mochila (mesma ação da tecla G).
