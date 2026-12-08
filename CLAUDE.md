# CLAUDE.md

Instruções para o Claude ao trabalhar neste repositório. O dono é **Gustavo Marques**
(GitHub: `Dev-GustavoMarques`), estudante de Engenharia de Software.

## O que é este repositório

O **site de portfólio** (GitHub Pages, https://dev-gustavomarques.github.io/), publicado direto
da branch `main`. O perfil do GitHub (README com badges) mora em outro repositório,
`Dev-GustavoMarques/Dev-GustavoMarques`, e só é alterado quando o Gustavo pedir, dizendo qual
repositório ("no perfil" ou "no site").

| Arquivo | Papel |
|---|---|
| `index.html` | Site, tema escuro fixo (`#121212`, texto branco), cartões e lista em tópicos |
| `portfolio.pdf` | Currículo para enviar, uma página (o site tem um botão que o baixa) |
| `curriculo.md` | Currículo em texto Markdown, mesmo conteúdo do site |
| `README.md` | Descrição curta do repositório (não é currículo) |

Não há automação (CI/CD), scripts nem outros arquivos. Não criar nenhum sem pedido.

Tudo aqui é público: nunca incluir RA, senhas, tokens, documentos ou arquivos privados.

## Como trabalhamos

- O Gustavo pede a alteração no chat. O Claude edita e entrega o arquivo para download.
- O Claude só mexe na `main` (merge) quando o Gustavo pedir. Nunca fazer push direto na `main`:
  criar branch, commitar e abrir pull request.
- Mensagens de commit no imperativo e em português: `Atualiza a experiência no portfólio`.
- Um pull request por assunto, com descrição do que mudou.

## Regra principal: uma informação muda, HTML, PDF e Markdown mudam

Ao alterar qualquer dado (cargo, datas, certificação, habilidade, contato, objetivo), atualizar
o `index.html`, o `portfolio.pdf` e o `curriculo.md` com a mesma informação. Nada confere os
arquivos automaticamente, então reler os três antes de entregar. Se o dado também aparece no README do perfil (contato,
cargo, links), avisar o Gustavo para pedir a atualização lá.

## Decisões do Gustavo (não desfazer sem pedido)

- **Sem projetos** no portfólio. Ele ainda não os tem e prefere não listá-los.
- O HTML é simples de propósito por enquanto. Não redesenhar sem pedido.
- O PDF tem uma página (convenção para leitura rápida de recrutador, não limite técnico).
- Nome no portfólio e currículo: **Gustavo Marques**.
- O cargo atual (JR Games e Infor, desde abril de 2025) está em **tempo presente**
  ("atendo", "faço"). Não voltar para o passado.
- Habilidade só entra se ele afirmar que a tem. Não inventar habilidade, certificação, cargo,
  data ou número.

## Idioma e tom

- Português do Brasil em tudo: textos, commits e descrições de PR.
- Direto e objetivo. Sem exagero nem elogio vazio. Se algo estiver errado ou fraco, dizer antes
  de qualquer outra coisa.
