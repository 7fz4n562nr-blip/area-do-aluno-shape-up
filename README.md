# Área do Aluno — Shape Up (GitHub Pages)

Site estático da área do aluno, pronto para publicar no GitHub Pages.
É a mesma área que hoje vive no link do Muse — só que hospedada fora dele,
para que o "Adicionar à Tela de Início" funcione nativo: nome "Área do Aluno",
ícone com a logo da Shape Up e abertura direto na página, sem login no Muse.

## Arquivos

- `index.html` — página única: login por código, treino do mês, evolução e área do professor
- `manifest.webmanifest` — PWA (nome, ícone, standalone, cores pretas)
- `icons/image.png` — apple-touch-icon (PNG de verdade, 1024×1024: o iOS não aceita
  SVG como ícone de tela inicial; enviado pela interface web, ver passo 3)
- `icons/icon-192.svg`, `icons/icon-512.svg` — ícones do manifest (SVG com o
  PNG embutido em base64, para o push aceitar como texto)
- `img/logo.svg` — logo Shape Up (emblema, SVG com o PNG embutido)
- `img/fig-*.svg` — 18 figuras originais de exercícios (bonequinhos genéricos
  com músculo, em vermelho sobre preto; nada de cópia do Lyfta, nada de Bender;
  cada SVG carrega o PNG original embutido em base64, sem perda de qualidade)

## Como publicar

1. Criar um repositório no GitHub (ex.: `area-do-aluno-shape-up`).
2. Subir todo o conteúdo desta pasta para a raiz do repositório.
   (O conector do Muse só envia arquivos de texto, por isso as imagens
   estão como SVG com o PNG embutido — o push aceita normalmente.)
3. Enviar o ícone (PNG de verdade, 1024×1024) pela interface
   web do GitHub: no repositório, Add file → Upload files → escolher o
   arquivo dentro da pasta `icons/`. Ele fica como `icons/image.png`, que é
   o caminho apontado no `index.html`. Sem ele, o iPhone não usa a
   logo como ícone da tela inicial.
4. Em Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
   Branch: **main**, pasta **/ (root)**. Salvar.
5. O site fica no ar em `https://<usuario>.github.io/area-do-aluno-shape-up/`
   (alguns minutos após o primeiro push).
6. Encurtar o link (ex.: is.gd) e mandar aos alunos no WhatsApp.

**Importante:** todos os caminhos de assets são relativos (`img/...`, `icons/...`,
`start_url: "."`). Não usar caminhos absolutos — o GitHub Pages serve o site
abaixo de `/<repo>/`.

## Códigos de acesso (os mesmos já distribuídos)

- Humberto Luiz — `420421` — treino de Novembro 2026
- Priscilla Ribeiro — `230406` — treino de Agosto 2026
- Pedro Barros — `780409` — treino de Agosto/Setembro 2026
- João Lucas Melo — `963082` — treino de Novembro 2026
- Rubens (professor) — `420420` — abre a área do professor

## Comportamento

- Código errado: "Código não confere, confere os 6 dígitos e tenta de novo".
- 3 erros seguidos: aviso "Opa, confere o código com calma — são 6 dígitos"
  + contagem de 15 segundos; depois libera de novo.
- O login fica salvo no celular do aluno (não precisa digitar toda vez).
- A área do professor lista alunos, códigos, mês do treino atual e "Ver treino".
- Aluno novo ou treino novo: atualizar os dados em `index.html` e subir de novo.
  O link e os códigos não mudam.

## Limite honesto (o mesmo da versão no Muse)

O código é uma trava leve na tela: como a página é estática, os códigos e os
treinos ficam dentro do código-fonte da página. Quem souber olhar o código-fonte
vê todos os códigos. A proteção real continua sendo o link, que só vai para
quem é aluno. Login de verdade, com validação no servidor, exigiria um app com
backend — outro projeto, com custo.

## Fontes dos dados

Treinos reconstruídos dos designs do Canva (Humberto p. 53, Priscilla p. 9,
Pedro p. 15) e histórico/avaliações do levantamento em
`~/workspace/goals/shape-up-online-consulting-overhaul/hidden_files/historico-evolucao-3-alunos.md`.
Meses antigos mostram só mês + divisão + observações — nenhuma lista de
exercícios antiga foi inventada.
