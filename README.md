# FinançasPRO

Controle financeiro pessoal, 100% offline, em uma única página (PWA).

## Arquivos do projeto

```
financaspro/
├── index.html        ← o app inteiro (HTML + CSS + JS)
├── manifest.json      ← configuração do PWA (nome, ícone, cores)
├── sw.js               ← service worker (funcionamento offline)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

Mantenha exatamente essa estrutura de pastas — o `manifest.json` e o `sw.js`
referenciam os caminhos `icons/icon-192.png` etc. em relação à raiz do site.

## Como publicar no GitHub Pages (passo a passo)

1. Crie um repositório novo no GitHub (ex: `financaspro`).
2. Envie estes arquivos mantendo a estrutura de pastas acima
   (pelo site do GitHub: **Add file → Upload files**, arrastando a pasta
   inteira, ou via `git push` se preferir linha de comando).
3. No repositório, vá em **Settings → Pages**.
4. Em **Branch**, selecione `main` (ou `master`) e a pasta `/ (root)`.
5. Clique em **Save**. Em alguns minutos o GitHub te dará uma URL do tipo:
   `https://seu-usuario.github.io/financaspro/`
6. Abra essa URL no iPhone pelo Safari, toque em **Compartilhar →
   Adicionar à Tela de Início**. O app abre como aplicativo, em tela cheia,
   com ícone próprio.

## Por que isso importa

- O service worker (`sw.js`) só funciona em **HTTPS** — por isso o GitHub
  Pages é uma boa escolha gratuita: ele já serve tudo em HTTPS.
- A função "Usar Dados Copiados" (colar dados via texto) também depende de
  HTTPS — não funciona testando o arquivo localmente como `file://`.

## Dados

Todos os seus dados ficam salvos apenas no `localStorage` do navegador do
seu iPhone — nada é enviado para nenhum servidor. Use **Config → Exportar
Dados** (ou a nova opção de colar via texto) para fazer backups.
