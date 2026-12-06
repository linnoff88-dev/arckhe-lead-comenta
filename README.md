# lead-comenta

[![lead-comenta: comentário vira guia](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-lead-comenta/guia/index.html)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O lead-comenta cria a página do "guia grátis" que você promete quando diz "comenta PALAVRA que eu te mando". Serve para quem posta carrossel ou reel com esse convite e precisa ter o material pronto antes de publicar. Você dá a palavra, o tema e uma fonte (uma página ou um arquivo de texto); ele escreve um guia curto de 4 a 7 passos só com o que está na fonte, gera uma página no padrão ARCKHÉ AI e os textos prontos para responder o comentário, a mensagem direta e o story. Precisa de Python 3 e do Claude Code; a publicação é pelo GitHub Pages.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-lead-comenta/guia/**

## Usar

```bash
cd ~/projetos/lead-comenta
python3 lead.py nova AGENTE --tema "6 tarefas chatas que um agente faz" --fonte https://linnoff88-dev.github.io/arckhe-lead-comenta/guia/
python3 lead.py lista              # palavras e links
python3 lead.py resposta AGENTE    # textos prontos para responder
git add -A && git commit -m "guia AGENTE" && git push   # a página vai ao ar
```

Página: `https://linnoff88-dev.github.io/arckhe-lead-comenta/paginas/<palavra/>/` · exemplo: [AGENTE](https://linnoff88-dev.github.io/arckhe-lead-comenta/paginas/agente/).

## O processo, do início ao fim

🧠 sessão com o Nei · ⚙️ script · 🤖 `claude -p` (assinatura)

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Palavra + tema | vem do carrossel-arckhe, do r7ex ou do Nei | 🧠 |
| 2 | Fonte | página do https://linnoff88-dev.github.io/arckhe-lead-comenta/guia/ do projeto ou arquivo .md com o conteúdo | 🧠 |
| 3 | Guia | `lead.py nova PALAVRA --tema … --fonte …` → texto só da fonte | 🤖 |
| 4 | Página + respostas | `paginas/<palavra>/index.html` e `respostas.md`; registro em `palavras.json` | ⚙️ |
| 5 | Publicar | `git push` → GitHub Pages | ⚙️ |
| 6 | Responder quem comentou | à mão com `respostas.md` (envio automático: ver `DECISAO-DM.md`) | 🧠 |

## Limites

- Não envia mensagens: ver `DECISAO-DM.md`.
- O guia sai só do que está na fonte; fonte pobre = guia curto.
- Resposta pública no comentário vai sem link (o Instagram tende a esconder comentário com link).

Licença: MIT.
