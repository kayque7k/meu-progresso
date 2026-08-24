# Meu Progresso — páginas públicas

Site estático com os documentos legais do app **Meu Progresso** (Android/iOS, `com.wolfdeveloper.marcozero`).
HTML puro, sem build e sem dependências — publicado pelo GitHub Pages.

## Páginas

| Arquivo | URL pública |
|---|---|
| `index.html` | https://kayque7k.github.io/meu-progresso/ |
| `termos/index.html` | https://kayque7k.github.io/meu-progresso/termos/ |
| `privacidade/index.html` | https://kayque7k.github.io/meu-progresso/privacidade/ |

As duas últimas são as URLs compiladas no app (`kAppTermsUrl` e `kAppPrivacyUrl`, em `app/lib/constants.dart`)
e as informadas nas fichas da Play Store e da App Store. **Mudar esses caminhos quebra os links do app** —
se precisar reorganizar, atualize as constantes e publique uma versão nova.

## Como publicar

GitHub Pages em **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
Todo push em `main` republica sozinho (leva ~1 minuto).

## Manutenção

- Cores e tipografia acompanham o design system do app: vermelho `#D32F2F` (claro) / `#FF6B6B` (escuro),
  grafite `#2F3437`, fundos `#FCFCFC` / `#000000`. Tema claro/escuro automático (`prefers-color-scheme`).
- `assets/logo.png` é derivado de `app/assets/images/logo.png` (256 px).
- Ao mudar o que o app coleta ou como trata dados, **atualize a Política e a data no topo** — as lojas
  conferem esse link, e o texto precisa descrever o comportamento real.
