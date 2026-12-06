# Qualidade Prix&Bin

Os testes automáticos que todo site da Prix&Bin precisa passar antes de ir pro ar,
num lugar só. Cada site chama este repositório em vez de carregar a própria cópia
dos testes — melhorou aqui, melhorou em todos.

O que cada verificação significa está no documento
**`padrao-testes-prixbin.md`**, o padrão de testes da Prix&Bin.

## Como ligar num site

Crie `.github/workflows/qualidade.yml` no repositório do site:

```yaml
name: Qualidade Prix&Bin

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch: # botão "Run workflow" para rodar à mão

concurrency:
  group: qualidade-${{ github.ref }}
  cancel-in-progress: true

jobs:
  qualidade:
    uses: PrixBin14/qualidade-prixbin/.github/workflows/site-estatico.yml@main
    with:
      paginas: "/,/contato/,/sobre/"
```

Pronto. É só isso que fica no repositório do site.

## Opções

Só `paginas` é obrigatória. As outras têm padrão e você mexe quando o site fugir do comum.

| Opção | Padrão | Para que serve |
| --- | --- | --- |
| `paginas` | — | As páginas testadas, separadas por vírgula. Se o site tiver sitemap, o teste de SEO usa o sitemap e esta lista serve de reserva. |
| `modo` | `producao` | Em `demo`, o `noindex` é esperado e não reprova. Site de verdade: deixe no padrão. |
| `node` | `22.x` | Versão do Node que compila o site. |
| `comando-build` | `npm run build` | Comando que compila. Use `""` em site sem build. |
| `pasta-build` | `dist` | Pasta com o site pronto. Use `"."` em site sem build. |
| `htaccess` | `public/.htaccess` | Arquivo conferido na camada B. Use `""` para não conferir (hospedagem sem Apache). |
| `capturas` | `true` | Guarda a home em 390 e 1280 px junto do relatório. |

### Exemplo: site sem build, HTML na mão

```yaml
jobs:
  qualidade:
    uses: PrixBin14/qualidade-prixbin/.github/workflows/site-estatico.yml@main
    with:
      paginas: "/,/contato/"
      comando-build: ""
      pasta-build: "."
      htaccess: ".htaccess"
```

## O que ele confere

| Camada | Verificações |
| --- | --- |
| A · Código | A4 vulnerabilidades em dependências de produção, A3 build, A9 a CSP combina com o que o build gerou |
| B · Servidor | B1b os sete cabeçalhos de segurança e o `Options -Indexes` no `.htaccess` |
| C · Acessibilidade | C1 axe, C2 teclado, C7 rolagem lateral, C8 tamanho de alvo, C9 movimento reduzido, C10 piscadas |
| D · Desempenho | D5 peso (300 KB de código, 1,5 MB total), D6 imagens, D7 fontes |
| E · SEO | E1 título, descrição, canônico, Open Graph |
| F · Privacidade | F8 serviços de terceiros (LGPD) |
| G · Conteúdo | G4 links quebrados, G6 capturas de 390 e 1280 px, G9 texto de rascunho esquecido |

Reprova a entrega se qualquer uma falhar. O relatório e as capturas ficam
guardados 30 dias em **Actions → a execução → Artifacts**.

## O relatório diz que falhou. E agora?

Abra a execução em **Actions** e clique no passo vermelho: cada script escreve o
endereço da página e o que achou, em português. Os três scripts rodam contra o
site num servidor local dentro do GitHub, então o que eles acham também acontece
no site de verdade.

## Mexer nos testes

Os scripts ficam em `scripts/`. São Node puro com Playwright e axe-core, sem
framework. O `scripts/package.json` existe só para marcar `"type": "commonjs"`,
porque os sites usam módulos ES e os scripts usam `require`.

Qualquer mudança aqui vale para todos os sites na execução seguinte. Mexeu num
script? Rode o workflow à mão num site antes de considerar pronto.

---

Desenvolvido por Prix&Bin Webdesign

## Guias complementares

- [`guias/blindagem-iframe-script-widgets.md`](guias/blindagem-iframe-script-widgets.md): boas praticas e testes para `iframe`, `script` e widgets embutidos (CSP, SRI, `sandbox`, `postMessage`). Complementa a camada B (seguranca) do padrao; use ao embutir widgets em sites de clientes.
- [`guias/roteiro-lgpd-prixbin.pdf`](guias/roteiro-lgpd-prixbin.pdf): roteiro de uma pagina com o que definir de LGPD antes de escrever a politica de privacidade (dados, finalidade, base legal, controlador e operador, protecao, politica publica). Apoia a camada F (LGPD) do padrao.
