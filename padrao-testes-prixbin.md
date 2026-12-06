# Padrão de testes de sites — Prix&Bin

**v2.1 · 04/12/2026** · substitui e unifica os três documentos anteriores:
`padrao-testes-sites.md` (v1), `PADRAO.md` (padrão de qualidade) e o `LEIA-ME.md` dos scripts.
A partir daqui, **este é o único documento**. Os outros podem ser arquivados.

Vale para **todo site que a Prix&Bin faz ou mantém**: o nosso (Next.js + Vercel + Supabase), os de clientes
(PHP + MySQL na HostGator) e os demonstrativos (Astro estático).

*Desenvolvido por Prix&Bin Webdesign*

---

## 1. Como este documento funciona

Cada verificação tem um **código** (A1, C8…) e aparece **uma única vez**, na camada a que pertence.
As colunas dizem tudo o que você precisa saber sobre ela:

| Coluna | O que significa |
|---|---|
| **Quando** | 🔁 a cada alteração (automático no GitHub) · 🚀 antes de publicar · 📅 mensal no site no ar · ⚡ só quando mudou algo específico |
| **Nível** | **M** = mínimo, bloqueia a entrega · **R** = recomendado, padrão para cliente novo · **O** = opcional |
| **Onde** | 🤖 roda sozinho na nuvem · 🌐 precisa do Chrome da Prix · 👩 só a Prix (logins dela) · 🖥️ terminal do computador da Prix |

**Está pronto para entregar** quando: todas as verificações **M** passaram, as **R** passaram ou têm
justificativa escrita, o monitor e os links da semana estão verdes, não há alerta aberto do Dependabot
e o relatório de entrega foi gerado.

### Regras de ouro

1. **Só leitura em produção.** Nenhum POST de teste em formulário no ar, exceto o teste de e-mail combinado (G2).
2. **Entrada maliciosa e força bruta só no ambiente local.** Em produção, no máximo 3 ou 4 requisições de conferência.
3. **Volume baixo.** A Vercel bloqueia (`x-vercel-mitigated: challenge`, 403) com muitas requisições seguidas.
   Se aparecer, **pare 5 a 10 minutos**: é a proteção funcionando, não falha do site.
4. **Nunca ler nem imprimir** chaves, senhas ou tokens. Os scripts mostram só o prefixo.
5. **Achou problema, não corrige na hora.** Vai para o relatório como proposta; a Prix decide.
6. **Teste automático não substitui olhar a tela.** Nenhum script aqui pega "ficou feio" ou "ficou torto"
   (ver G8). O CSS existir também não garante que a animação roda: confira no navegador.
7. **`pwd` antes de comando que apaga.** Todo bloco de terminal que tem `rm`, `git rm` ou `mv -f` começa com
   `cd` e `pwd`, e a pessoa confere o caminho **antes** de seguir. `cd` para pasta que não existe falha calado
   e os comandos seguintes rodam no lugar errado — aconteceu duas vezes em 04/12/2026, por caminho errado
   no roteiro. Nunca deixar `NOME` ou outro espaço em branco para preencher: olhar o nome e escrever.
8. **Teste verde sem medição é pior que teste vermelho.** Script que não acha nada pode não ter medido nada
   (ver o aviso do `content-visibility` na camada C). Ao escrever ou mudar um script, provar que ele
   **reprova** um caso ruim de propósito antes de confiar no "passou".

---

## 2. Preparação (uma vez por sessão)

Numa pasta de rascunho, **nunca dentro do repositório do cliente**:

```bash
mkdir -p "$SCRATCH/testes" && cd "$SCRATCH/testes" && npm init -y >/dev/null
npm i axe-core --no-fund            # conferir antes: npm view axe-core version && npm audit
cp /mnt/project-files/testes/scripts/*.js .
export NODE_PATH=$(npm root -g)     # usa o Playwright já instalado no ambiente
export NODE_USE_ENV_PROXY=1         # sem isto o Node não passa pelo proxy da nuvem
```

Clone **completo** do repositório: `git fetch --unshallow` (o clone da nuvem vem raso e esconde o histórico).

O domínio precisa estar em **Allowed domains** do ambiente da nuvem. Já liberados: `prixebin.com.br`,
`www.prixebin.com.br`, `site-industria.com.br`, `api.ssllabs.com`, `securityheaders.com`.
Para um cliente novo, pedir pelo card de aprovação. A nuvem só sai por **HTTPS**: teste de `http://` é no navegador.

### Os scripts

Os quatro que rodam no GitHub (`a11y-paginas.js`, `seo-paginas.js`, `extras-paginas.js`, `servidor.js`, mais o
`capturas.js`) moram em **`PrixBin14/qualidade-prixbin/scripts/`** e são mantidos lá — nunca em cópia dentro
do repositório de um site. Os de sondagem (`.sh`) continuam rodando à mão.

| Script | O que faz | Exemplo |
|---|---|---|
| `sondar-producao.sh` | redirecionamentos, cabeçalhos, cookies, robots, sitemap, 404, arquivos expostos, listagem de pastas, CORS | `bash sondar-producao.sh https://www.site.com.br` |
| `segredos-historico.sh` | chaves no código e no histórico do git (mostra só o prefixo) | `bash segredos-historico.sh ~/repo` |
| `seo-paginas.js` | título, descrição, canonical, robots, h1, Open Graph, JSON-LD, hreflang, alt, links quebrados | `BASE=https://www.site.com.br node seo-paginas.js` |
| `a11y-paginas.js` | axe-core (WCAG 2.2 AA), teclado, foco visível, rolagem horizontal de 320 a 1440 px, erros de console | `BASE=… LANGS=pt,en,es LANG_COOKIE=pb-lang EXTRA=/legal node a11y-paginas.js` |
| `lgpd-consentimento.js` | nada é medido antes da escolha; Aceitar e Recusar equivalentes; Recusar não dispara medição | `BASE=… node lgpd-consentimento.js` |
| `extras-paginas.js` **(novo na v2)** | peso da página, terceiros, textos de rascunho, alvo de toque, movimento reduzido, piscadas, imagens, fontes | `BASE=… PAGINAS=/,/sobre/ node extras-paginas.js` |

Para produção a partir da nuvem: `PROXY=$HTTPS_PROXY` nos scripts com navegador.

> **Correção aplicada na v2:** o `seo-paginas.js` acusava "img sem alt" em imagens decorativas escritas
> como `<img alt>` (atributo vazio sem aspas, que é HTML válido e correto). O teste agora é `/\balt[=\s>]/`.

### Site que ainda não está hospedado

Dá para rodar quase tudo contra o **build local**: `npx astro build` (ou `npm run build`) e servir a pasta
`dist/` num servidor estático. Três ressalvas:

- Os **cabeçalhos de segurança não aparecem**, porque vêm do `.htaccess` ou do `vercel.json`. Nesse caso,
  revise o arquivo de configuração à mão (B1b) e repita B1 depois de publicar.
- A página **404 personalizada não é servida** por um servidor estático simples, que devolve o 404 dele.
  Teste `/404.html` direto, e confirme o `ErrorDocument` só depois de publicar.
- Lighthouse local **não vale como nota oficial**. Serve para comparar antes × depois.

---

## 3. Os três momentos

| Momento | Quando | O que roda | Tempo |
|---|---|---|---|
| **Rápido** | toda alteração, antes do merge | tudo marcado 🔁, nas páginas alteradas | 10–15 min |
| **Completo** | site novo antes de publicar · antes de entregar · **1× por mês** em cada site no ar | tudo neste documento | 1–2 h |
| **Gatilho** | mudou banco, chave, variável de ambiente, dependência ou hospedagem | B5, B9, A1, A2, A4 | 20 min |

### O que o GitHub faz sozinho

Os testes rodáveis moram num repositório só: **`PrixBin14/qualidade-prixbin`** (público), montado em 04/12/2026.
Cada site **chama** esse workflow em vez de carregar a própria cópia dos scripts.

| Onde | O que tem |
|---|---|
| `qualidade-prixbin/.github/workflows/site-estatico.yml` | o workflow reutilizável, com as verificações abaixo |
| `qualidade-prixbin/scripts/` | `a11y-paginas.js`, `seo-paginas.js`, `extras-paginas.js`, `servidor.js`, `capturas.js` |
| `qualidade-prixbin/README.md` | como ligar num site e as opções disponíveis |
| no repositório de cada site | **só** `.github/workflows/qualidade.yml`, com ~22 linhas |

O que ele confere a cada push na `main` e a cada PR: **A4, A3, A9, B1b, C1, C2, C7, C8, C9, C10, D5, D6, D7,
E1, F8, G4, G9**, mais as capturas de 390 e 1280 px (G6, que alimenta o G8). Leva cerca de 2 min 30 s.

Para ligar num site novo, no repositório dele:

```yaml
jobs:
  qualidade:
    uses: PrixBin14/qualidade-prixbin/.github/workflows/site-estatico.yml@main
    with:
      paginas: "/,/contato/,/sobre/"
```

Só `paginas` é obrigatória. As outras opções (`modo`, `node`, `comando-build`, `pasta-build`, `htaccess`,
`capturas`) estão no README do repositório central. Em site demonstrativo, acrescentar `modo: demo`.

Cada execução gera o artefato **qualidade-relatorio** (capturas e saída dos scripts), guardado 30 dias.
É dele que sai a seção "Qualidade" do relatório de entrega.

**Por que público:** o workflow precisa baixar os scripts do repositório central, e a credencial automática
de cada execução só enxerga o próprio repositório. Com o central privado, cada site precisaria de um token
pessoal guardado como *secret* — mais uma senha para gerenciar e vencer. Nos scripts não há nada sigiloso.

**Por que `@main` e não `@v1`:** com `@main`, melhorar um teste melhora todos os sites na execução seguinte —
que é a razão de existir do repositório central. O preço é real: **erro no central quebra todos os sites juntos.**
Enquanto são 2 ou 3 sites, vale. Passando disso, revisar e considerar versões fixas.

**Ao mexer num script do central:** rodar o workflow à mão (`Actions` → `Run workflow`) em um site antes de
considerar pronto. Vale a regra de ouro 8: provar que o script reprova um caso ruim de propósito.

O que **ainda não** está automatizado e continua à mão: Lighthouse/PageSpeed oficial, SSL Labs, monitor de
disponibilidade, Dependabot e os testes de fluxo do projeto.

---

## 4. Camada A · Código e dependências

| # | O que verifica | Como | Passa quando | Quando | Nível | Onde |
|---|---|---|---|---|---|---|
| A1 | Tipos (Next/TS) | `npx tsc --noEmit` | sem erro | 🔁 | M | 🤖 |
| A1-PHP | Sintaxe PHP | `find . -name '*.php' -not -path './vendor/*' -print0 \| xargs -0 -n1 php -l \| grep -v 'No syntax errors'` | nada impresso | 🔁 | M | 🤖 |
| A2 | Lint | `npx eslint .` | 0 erros | 🔁 | M | 🤖 |
| A3 | Build | Next: `npx next build` com variáveis de exemplo, depois `git checkout next-env.d.ts`. Astro: `npx astro build` | termina sem erro | 🔁 | M | 🤖 |
| A4 | Vulnerabilidades em dependências | `npm audit --omit=dev` e `npm audit` · `composer audit` | **0 em produção**; em dev, registrar e propor atualização | 🔁 ⚡ | M | 🤖 |
| A5 | Dependências desatualizadas | `npm outdated` · `composer outdated --direct` | listar; versão maior nova vira proposta, nunca atualização automática | 📅 | R | 🤖 |
| A6 | Versão do PHP do servidor | cPanel → "Selecionar versão do PHP" + php.net/supported-versions | versão com suporte de segurança. **PHP 8.2 perde suporte em 31/12/2026**: usar 8.3+ | 📅 | M | 👩 |
| A7 | Produção = código revisado | Vercel: `list_deployments` e comparar com `origin/main`. PHP: data dos arquivos no cPanel × último pacote. **Hospedagem compartilhada: depois de publicar, baixar o arquivo pela URL dele** (`curl -s https://site/_astro/arquivo.css \| head -40`) e conferir que é a versão nova | mesmo commit, e o arquivo no ar é o que foi enviado | 🚀 | M | 🤖 / 👩 |
| A8 | Erros em produção | Vercel: `get_runtime_logs` (última hora) · PHP: `error_log` no cPanel | nenhum erro novo sem explicação | 📅 | M | 🤖 / 👩 |
| **A9** | **CSP × código gerado** | procurar no que o build gerou tudo que a CSP bloqueia: `<script>` sem `src`, `<style>`/`style=`, e **imagem em `data:` URI** (`grep -rl 'data:image' dist/ --include='*.css' --include='*.html'`) | nada embutido e nenhum `data:` URI, quando a CSP não tem `nonce`/hash | 🚀 | M | 🤖 |

> **Por que o A9 existe:** uma CSP bem fechada e um HTML com script embutido só se desentendem **depois**
> de publicar, e a página quebra sem erro visível no build. No Astro, `build: { inlineStylesheets: "never" }`
> resolve o lado do CSS.
>
> **O `data:` URI entrou na conta em 04/12/2026**, depois de acontecer de verdade: a seta dos `<select>` era
> uma imagem SVG em `data:` URI, funcionou a sessão inteira no servidor local e só quebrou no site no ar,
> porque `img-src 'self'` não aceita `data:`. O erro aparecia no console do navegador, **não no build**.
> Solução: desenhar a seta com `linear-gradient`, sem imagem nenhuma.
> Lição geral: **a CSP só é testada de verdade contra o HTML e o CSS que o build gerou, não contra o código-fonte.**

---

## 5. Camada B · Segurança

| # | O que verifica | Como | Passa quando | Quando | Nível | Onde |
|---|---|---|---|---|---|---|
| B1 | Cabeçalhos de segurança | `sondar-producao.sh` (seção 2) | HSTS, CSP, X-Frame-Options (ou `frame-ancestors`), X-Content-Type-Options, Referrer-Policy e Permissions-Policy presentes; **sem `unsafe-inline` em script-src**; sem `X-Powered-By` | 🚀 📅 | M | 🤖 |
| **B1b** | **Revisão do arquivo de configuração** *(novo)* | ler `.htaccess`, `vercel.json` ou `next.config` | os mesmos cabeçalhos do B1, mais `Options -Indexes` e bloqueio de arquivos começados por ponto | 🔁 | M | 🤖 |
| B2 | CSP funcionando | `a11y-paginas.js` acusa erros de console; procurar "Content Security Policy" | nenhuma violação de CSP | 🚀 | M | 🤖 |
| B3 | SSL/TLS | `curl -s 'https://api.ssllabs.com/api/v3/analyze?host=www.site.com.br&fromCache=on&maxAge=72'` até `status: READY` (uma análise por vez) | **A+** (A só com motivo conhecido); certificado com mais de 20 dias | 📅 | M | 🤖 |
| B3b | Nota oficial de cabeçalhos | securityheaders.com e developer.mozilla.org/observatory | SecurityHeaders **A+**, Observatory **A** ou melhor | 🚀 | R | 🌐 |
| B4 | Cookies | `sondar-producao.sh` (seção 2) + aba Application | todo cookie de sessão com `Secure`, `HttpOnly` e `SameSite`; nenhum cookie não essencial antes do consentimento | 🚀 📅 | M | 🤖 |
| B5 | Segredos no código **e no histórico** | `bash segredos-historico.sh /caminho/repo` | nada encontrado; se aparecer, a chave precisa estar **revogada** no painel do serviço | ⚡ 📅 | M | 🤖 |
| B6 | Arquivos expostos | `sondar-producao.sh` (seção 5) | `.env`, `.git`, backups, `phpinfo.php`, `composer.json`, `error_log`, `vendor/`, `phpmyadmin/` todos 403/404 | 🚀 📅 | M | 🤖 |
| B7 | Listagem de pastas | `sondar-producao.sh` (seção 6) | nenhum "Index of /" | 🚀 📅 | M | 🤖 |
| B8 | Áreas protegidas sem login | `curl -s -o /dev/null -w '%{http_code} %{redirect_url}'` em cada rota de painel e cada `/api` com dado pessoal | redireciona para o login (302/307) ou 401/403; **nunca 200 com dado** | 🚀 📅 | M | 🤖 |
| B9 | Banco Supabase | `get_advisors` (security e performance); tabelas sem RLS, grants do `anon`, buckets públicos | 0 tabela sem RLS, `anon` sem grant, buckets privados | ⚡ 📅 | M | 🤖 |
| B9-PHP | Banco MySQL | revisar o código: toda consulta com dado de fora usa *prepared statement*; usuário do banco só com as permissões que usa; senhas com `password_hash` | nenhum `query()` montado com `$_GET`/`$_POST` | ⚡ 📅 | M | 🤖 / 👩 |
| B10 | Validação no servidor e entrada maliciosa | **só local.** JSON inválido, campos faltando, tipos errados, quebra de linha no e-mail, `<script>`, `' OR 1=1--`, corpo de 200 KB, `Origin: https://evil.example`, método errado | 400/403/405/413 com mensagem genérica; nada de 500 com detalhes; HTML escapado no e-mail | 🚀 | M | 🤖 |
| B11 | Anti-spam dos formulários | local: honeypot preenchido e envio em menos de 2 s | aceita "de mentira" e descarta, sem enviar e-mail | 🚀 | R | 🤖 |
| B12 | Limite de envios | **um único IP** (local, ou 4 cliques no navegador). A nuvem troca de IP a cada requisição: conferir a contagem no banco | 4º envio no mesmo minuto recebe 429 | 🚀 | R | 🤖 / 🌐 |
| B13 | CORS | `sondar-producao.sh` (seção 7) | nenhuma `/api` responde `Access-Control-Allow-Origin` para origem estranha | 🚀 📅 | M | 🤖 |
| B14 | Upload (se houver) | local: enviar `.php`, `.svg` com script, `foto.jpg.php`, arquivo de 50 MB | rejeita por tipo real, limita tamanho, salva fora da raiz pública ou sem execução | 🚀 | M | 🤖 |
| B15 | Itens do padrão PHP | checklist da skill **seguranca-php-mysql** (sessão, CSRF, XSS, permissões, atualização por .zip, backup) | todos marcados | 🚀 | M | 🤖 / 👩 |
| B16 | Hospedagem compartilhada | cPanel: cada cliente em conta/pasta separada, permissões 644/755, `config.php` fora da raiz pública, backup recente | ok | 📅 | M | 👩 |

---

## 6. Camada C · Acessibilidade (WCAG 2.2 AA)

| # | O que verifica | Como | Passa quando | Quando | Nível | Onde |
|---|---|---|---|---|---|---|
| C1 | Regras automáticas em **todas as páginas e idiomas** | `a11y-paginas.js` (axe-core, WCAG 2.0/2.1/2.2 A e AA + boas práticas). O script **força visibilidade e rola a página** antes de medir: `content-visibility: auto` e `loading="lazy"` deixam conteúdo sem renderizar, e aí o axe lê cor errada | **0 violações** críticas e sérias; moderadas viram proposta | 🔁 | M | 🤖 |
| C2 | Teclado e foco visível | mesmo script | 1º Tab = "Pular para o conteúdo"; todo item focado tem contorno visível; nada inalcançável | 🔁 | M | 🤖 |
| C3 | Componentes interativos no teclado | abrir e fechar menu, FAQ, modal, carrossel e banner de cookies só com Tab, Enter, Espaço e Esc | tudo funciona; ao fechar o modal, o foco volta ao lugar certo | 🚀 | M | 🤖 |
| C4 | Contraste | axe mede cor sólida. **Degradê e texto sobre imagem o axe pula** ("incomplete"): calcular as pontas à mão | texto normal ≥ 4,5:1; texto grande (≥ 24 px, ou ≥ 18,66 px negrito) ≥ 3:1 | 🚀 | M | 🤖 |
| C5 | WAVE | wave.webaim.org na home e nas 2 ou 3 páginas mais importantes | 0 erros e 0 erros de contraste; alertas explicados | 🚀 | R | 🌐 |
| C6 | Leitor de tela | NVDA (Windows) ou VoiceOver (Mac): home, um formulário e o banner de cookies | títulos, rótulos, erros e botões lidos com sentido | anual | R | 👩 |
| C7 | Zoom e largura mínima | 200% de zoom e 320 px (o script mede a rolagem horizontal em 320, 375, 390, 768, 1024 e 1440) | sem rolagem lateral nem texto cortado | 🔁 | M | 🤖 |
| **C8** | **Alvo de toque** *(novo — WCAG 2.2, 2.5.8)* | `extras-paginas.js` mede a 390 px | todo link, botão e campo com pelo menos **24 × 24 px**. Exceções: link dentro de frase, e alvo pequeno com 24 px livres em volta | 🔁 | R | 🤖 |
| **C9** | **Movimento reduzido respeitado** *(novo)* | `extras-paginas.js` recarrega com `prefers-reduced-motion: reduce` | nenhuma animação infinita continua; o conteúdo não depende do movimento | 🔁 | M | 🤖 |
| **C10** | **Piscadas** *(novo — WCAG 2.3.1)* | `extras-paginas.js` lista animação infinita com ciclo menor que 1 s | nada que pisque **mais de 3 vezes por segundo**; conferir no navegador | 🚀 | M | 🤖 / 🌐 |
| **C11** | **HTML consistente** *(novo)* | no navegador: `id` repetido e hierarquia de títulos | nenhum `id` repetido; nenhum pulo de nível (h2 → h4) | 🔁 | R | 🤖 |

> **Cuidado com o `content-visibility: auto`** *(aprendido em 04/12/2026)*: ele é bom para desempenho, mas
> o conteúdo que não entrou na tela **não é renderizado**, e o axe lê a cor do elemento como se fosse a cor
> herdada do pai — o que gera uma **reprovação de contraste que não existe** (no caso real: botões verdes
> lidos como branco sobre cinza, 1,13:1). O PageSpeed desktop acusou acessibilidade 97 por isso.
>
> Como saber se é falso positivo: medir a cor do elemento **antes e depois de rolar até ele**. Se mudar,
> era o `content-visibility`. Na dúvida, tirar a propriedade e medir o desempenho de novo — no site da
> SpeedPrint não houve perda nenhuma (o LCP até caiu de 1,3 s para 1,2 s), e a acessibilidade foi a 100.
>
> O `a11y-paginas.js` já se protege disso (ver C1), mas **script que não se protege relata "nenhuma violação"
> sem ter medido nada** — foi o que aconteceu antes da correção.

---

## 7. Camada D · Desempenho

| # | O que verifica | Como | Passa quando | Quando | Nível | Onde |
|---|---|---|---|---|---|---|
| D1 | PageSpeed **por página**, celular e computador | pagespeed.web.dev (a API anônima vive sem cota, erro 429). Até 5 abas por vez | as 4 notas ≥ 90. **Meta da casa: 100** | 🚀 📅 | M | 🌐 |
| D2 | Core Web Vitals de laboratório | mesmo relatório | LCP ≤ 2,5 s · CLS ≤ 0,1 · TBT ≤ 200 ms (celular) | 🚀 📅 | M | 🌐 |
| D3 | Core Web Vitals reais (CrUX) | bloco "usuários reais" no PageSpeed; Search Console → Core Web Vitals | "Aprovado" (site pequeno costuma não ter dados: registrar "sem dados") | 📅 | R | 🌐 / 👩 |
| D4 | Medição semanal automática | tabela `site_saude` (cron de segunda, 9h UTC) | notas da última segunda gravadas | 📅 | R | 🤖 |
| **D5** | **Orçamento de peso** *(novo)* | `extras-paginas.js` | 1ª visita no celular: **HTML + CSS + JS ≤ 300 KB** e **total ≤ 1,5 MB**; todo arquivo de texto comprimido (gzip/brotli) | 🔁 | R | 🤖 |
| **D6** | **Imagens** *(novo)* | `extras-paginas.js` | `width` e `height` declarados (evita CLS); formato moderno (webp/avif); `loading="lazy"` fora da 1ª tela e **nunca** na imagem do LCP | 🔁 | R | 🤖 |
| **D7** | **Fontes** *(novo)* | `extras-paginas.js` | fonte **hospedada no próprio site** (nada de Google Fonts: é transferência de IP para fora), `font-display: swap`, subconjunto latino | 🚀 | R | 🤖 |

> Lighthouse rodado na nuvem ou no computador **não é nota oficial** (dá 91–97 até numa página perfeita,
> porque a CPU é outra). Use só para comparar antes × depois. A nota que vale é a do pagespeed.web.dev.

---

## 8. Camada E · SEO técnico

| # | O que verifica | Como | Passa quando | Quando | Nível | Onde |
|---|---|---|---|---|---|---|
| E1 | Títulos, descrições, canonical, robots, h1, Open Graph, JSON-LD, alt, links internos | `seo-paginas.js` | título até ~60 caracteres e único; descrição 70–160 e única; 1 h1; canonical apontando para si; JSON-LD válido; 0 link interno quebrado | 🔁 | M | 🤖 |
| E2 | robots.txt e sitemap | `sondar-producao.sh` (seção 3) | sitemap só com URLs 200 e indexáveis; robots bloqueia painel e API e aponta o sitemap | 🚀 📅 | M | 🤖 |
| E3 | Redirecionamentos 301 | URLs antigas com `curl -s -o /dev/null -w '%{http_code} %{redirect_url}'` | 301/308 para a página mais próxima; nenhuma cadeia de 3 ou mais saltos; sem www → com www | 🚀 | M | 🤖 / 🌐 |
| E4 | 404 de verdade | `sondar-producao.sh` (seção 4) | página inexistente responde **404**, não 200, e mostra a página personalizada | 🚀 | M | 🤖 |
| E5 | Dados estruturados | search.google.com/test/rich-results nas páginas com FAQ ou Serviço | "itens válidos"; avisos só de campos opcionais | 🚀 | R | 🌐 |
| E6 | hreflang | só se o idioma estiver na URL (/en, /es) | cada versão aponta as outras e a si mesma. **Idioma por cookie na mesma URL não usa hreflang** | 🚀 | R | 🤖 |
| E7 | Indexação | Search Console → Páginas, Sitemaps, Remoções | nenhuma página importante "não indexada" sem motivo | 📅 | M | 👩 |
| E8 | Exigências do Google Ads na página de destino | conferência visual: HTTPS, contato e CNPJ visíveis, Política no rodapé, sem pop-up que tampa o conteúdo, funciona no celular, sem link quebrado | tudo ok | 🚀 | R | 🤖 / 🌐 |
| **E9** | **Páginas órfãs** *(novo)* | comparar as páginas do build (ou do mapa do site) com as do `sitemap.xml` | nenhuma página pública fora do sitemap, e nenhuma URL no sitemap que não existe | 🚀 | R | 🤖 |
| **E10** | **O erro clássico de lançamento** *(novo, destacado de propósito)* | `curl -s https://site/robots.txt` e `grep -ri noindex dist/` | site no ar **nunca** com `noindex`, `X-Robots-Tag: noindex` ou `Disallow: /` esquecidos da homologação | 🚀 | M | 🤖 |

---

## 9. Camada F · LGPD

| # | O que verifica | Como | Passa quando | Quando | Nível | Onde |
|---|---|---|---|---|---|---|
| F1 | Banner de cookies equilibrado | `lgpd-consentimento.js` | "Aceitar" e "Recusar" com mesmo tamanho e mesmo destaque; o banner não some sozinho | 🚀 | M | 🤖 |
| F2 | Nada antes do consentimento | mesmo script | 0 medição e 0 terceiros antes da escolha; só cookies essenciais | 🚀 📅 | M | 🤖 |
| F3 | Recusar respeitado | mesmo script com `ESCOLHAS=recusar` (em produção, só recusar) | nenhuma medição depois de recusar, nem na página seguinte | 🚀 | M | 🤖 |
| F4 | Rever a escolha | link no rodapé que reabre o banner | existe e funciona | 🚀 | R | 🤖 |
| F5 | Política condizente com a coleta real | listar o que o site coleta (formulários, medição, cookies, armazenamento local, hospedagem, banco, e-mail, vídeo, WhatsApp) e conferir na Política | tudo citado em todos os idiomas; data de atualização coerente; canal do titular visível | 🚀 📅 | M | 🤖 |
| F6 | Retenção | consulta no banco: contatos com mais de 6 meses que não viraram cliente | 0, ou rotina mensal agendada | 📅 | R | 🤖 |
| F7 | Formulários pedem só o necessário | revisar os campos | nenhum campo sem finalidade declarada | 🚀 | M | 🤖 |
| **F8** | **Terceiros de verdade** *(novo)* | `extras-paginas.js` lista toda requisição para fora do domínio | o ideal é **zero**. Cada terceiro (fonte, CDN, mapa, vídeo, chat) precisa estar na Política e, se não for essencial, atrás do consentimento | 🚀 | M | 🤖 |

> **Sem medição, sem banner.** Um site que não carrega nenhum terceiro e usa só cookie essencial
> (idioma, sessão) **não precisa** de banner de cookies. Nesse caso F1, F3 e F4 ficam "não se aplica",
> e o que vale é o F8 provar que realmente não há terceiro nenhum.

---

## 10. Camada G · Funcional e conteúdo

| # | O que verifica | Como | Passa quando | Quando | Nível | Onde |
|---|---|---|---|---|---|---|
| G1 | Formulários (comportamento) | local: enviar válido e inválido | mensagens claras, no campo certo e com `aria`; o botão não envia duas vezes | 🚀 | M | 🤖 |
| G2 | E-mail chega de verdade | **combinar com a Prix**: 1 envio marcado "[TESTE]" em produção | chega em menos de 2 min, fora do spam, remetente do domínio | 🚀 | M | 👩 |
| G3 | SPF, DKIM, DMARC | mail-tester.com ou "Mostrar original" do e-mail do G2 | os três com *pass* | 🚀 📅 | M | 👩 |
| G4 | Links de WhatsApp | `seo-paginas.js` lista os `wa.me` | número certo, texto com acentos ok, abre em nova aba com `noopener` | 🔁 | M | 🤖 |
| G5 | Links externos | lista do `seo-paginas.js` | todos abrem (a nuvem não alcança alguns: conferir no navegador) | 📅 | R | 🌐 |
| G6 | Responsividade | `a11y-paginas.js` mede rolagem horizontal; capturas de 390 e 1440 px das páginas alteradas | sem rolagem lateral; nada sobreposto | 🔁 | M | 🤖 |
| G7 | Marca | rodapé com "Desenvolvido por Prix&Bin Webdesign" | presente | 🔁 | R | 🤖 |
| **G8** | **Olhar a tela** *(novo, e o mais importante)* | abrir cada página alterada no navegador, no computador e no celular, e **rolar até o fim** | nada torto, cortado, sobreposto ou sem contraste; animações realmente rodam; o texto faz sentido | 🔁 | M | 🌐 / 👩 |
| **G9** | **Texto de rascunho esquecido** *(novo)* | `extras-paginas.js` procura "lorem ipsum", "TODO", "inserir aqui", "(00) 00000", "exemplo@exemplo" | nada disso no site no ar | 🚀 | M | 🤖 |
| **G10** | **Dados de contato conferidos** *(novo)* | ler telefone, e-mail, CNPJ, endereço e horário no site e comparar com o que o cliente mandou por escrito | tudo igual ao combinado | 🚀 | M | 👩 |
| **G11** | **Favicon e compartilhamento** *(novo)* | `extras-paginas.js` + colar o link no WhatsApp e no LinkedIn | favicon aparece; a prévia mostra título, descrição e imagem certos (`og:image` com URL absoluta) | 🚀 | R | 🤖 / 🌐 |

---

## 11. Critérios por tipo de projeto

As opções abaixo são as do `site-estatico.yml` do repositório central (seção 3).

| Tipo | Como chamar | Particularidades |
|---|---|---|
| **Site estático (Astro)** | só `paginas:` | o padrão já é `comando-build: npm run build`, `pasta-build: dist`, `htaccess: public/.htaccess`. Cabeçalhos conferidos por B1b no `.htaccess` e por B1 depois de publicar |
| **Site estático (HTML na mão)** | `comando-build: ""`, `pasta-build: "."`, `htaccess: ".htaccess"` | sem build; o workflow pula `npm ci` e `npm audit` sozinho quando não há `package-lock.json` |
| **Site em PHP** | **não usa este workflow** | precisa de PHP rodando, que o `site-estatico.yml` não sobe. `composer audit` e `php -l` à mão; conformidade e Lighthouse no site publicado. Um workflow próprio para PHP ainda não existe |
| **Sistema PHP+MySQL** | **não usa este workflow** | SEO não se aplica a telas internas. Testes cobrem login, permissões e CRUD (skill `modulo-padrao-sistemas`) e segurança (skill `seguranca-php-mysql`). **Nunca usar dados reais de clientes nos testes** |
| **Next.js** | `pasta-build: out` quando exportado estático; `htaccess: ""` na Vercel | cabeçalhos em `next.config` ou `vercel.json`, então o B1b não se aplica: conferir por B1 depois de publicar |
| **Demonstrativo / prévia** | `modo: demo` | ver abaixo |

### Modo demonstração

Um site demonstrativo (vitrine de empresa fictícia, prévia antes de aprovar) inverte duas regras:

- **`noindex` é obrigatório, não erro.** Meta robots, `X-Robots-Tag` e `Disallow: /` ficam ligados de propósito,
  para não competir com negócios reais nem indexar empresa que não existe. O SEO do Lighthouse cai para
  ~69 por causa do `is-crawlable`: é o esperado, e a nota de SEO **sai do cálculo** (`nota-seo: '0'`).
  Assim E10 vira o contrário: antes de publicar de verdade, **tirar** o `noindex`.
- **Dado fictício é obrigatório.** Telefone, CNPJ, e-mail, depoimento e preço precisam estar marcados como
  demonstração na própria tela. G9 continua valendo para "lorem ipsum" e "TODO", que são descuido;
  "(00) 3456-0180" aqui é intencional. G10 vira: **nenhum dado real de pessoa ou empresa**.
- `sitemap.xml` é dispensável num site com `Disallow: /` (E2 e E9 ficam "não se aplica").

---

## 12. Ferramentas aprovadas

Preferência por código nativo: quase tudo aqui é `curl`, `git`, Node e o Playwright que já vem no ambiente.
Biblioteca de terceiros só onde não há equivalente nativo, e **sempre conferindo versão e vulnerabilidades antes**.

| Ferramenta | Versão conferida | Vulnerabilidades | Uso |
|---|---|---|---|
| **axe-core** (Deque, MPL-2.0) | 4.14.1 · conferida em 04/12/2026 | 0 (`npm audit`) | **única biblioteca instalada**; regras WCAG |
| Playwright | 1.63.0 no ambiente | — | já instalado, **não reinstalar** |
| Lighthouse | 13.6.0 | 0 | só comparação antes × depois |
| html-validate | 11.24.0 | 0 | opcional; o C11 já cobre o essencial sem instalar nada |
| SSL Labs API v3 | engine 2.4.3 | serviço externo | sem cadastro (a v4 exige e-mail registrado) |
| PageSpeed, WAVE, Rich Results, SecurityHeaders, Observatory | web | serviços externos | pelo navegador 🌐 |
| linkinator, @lhci/cli | — | 2 moderadas (glob, minimatch) | **não usar**; o `seo-paginas.js` cobre os links |
| pa11y | — | — | não usar: baixa um Chrome próprio e o axe já cobre |
| gitleaks, osv-scanner, testssl.sh, ZAP | — | não conferidas | dispensados; se um dia precisar, rodar pelo Remote Control 🖥️ |

---

## 13. Relatório

Salvar em `/mnt/project-files/testes/relatorio-<site>-<AAAA-MM-DD>.md`:

1. **Resumo em 3 linhas**: passou / falhou / não deu para testar.
2. Tabela por camada: código, resultado (✅ ⚠️ ❌ ⏭️) e evidência curta (número, comando ou link).
3. **Propostas de correção** em ordem de prioridade, cada uma com esforço estimado. Nada corrigido sem o ok da Prix.
4. O que precisa da Prix (👩) e o que ficou de fora, com motivo.
5. Registrar no documento de decisões a data da rodada e o link do relatório.

### Custo de minutos do GitHub Actions

Cada PR usa de 4 a 6 minutos; links 1 min por semana; monitor 1 min por dia. Uns 20 PRs no mês dão cerca de
150 minutos por projeto. Para economizar: `capturas: false` em PR só de texto, e monitor diário em vez de de hora em hora.
Para saber de queda em até 5 minutos, usar também um serviço externo gratuito (UptimeRobot ou Better Stack),
com a conta na Prix&Bin, não no cliente.

---

## Histórico

- **v2.1 · 04/12/2026** — primeira rodada do padrão em produção, no `demospeed.prixebin.com.br`, e as lições
  que ela rendeu. O que mudou: **A9** passou a procurar imagem em `data:` URI (quebrou só no site no ar,
  por `img-src 'self'`); **A7** passou a exigir baixar o arquivo pela URL dele depois de publicar (o cPanel
  ignorou um upload calado, porque "substituir arquivos existentes" estava desmarcado); **C1** registra que
  o script força visibilidade e rola a página, com o aviso sobre `content-visibility: auto` enganar o axe
  (reprovação de contraste que não existia, e um "nenhuma violação" falso antes da correção);
  **regras de ouro 7 e 8** (conferir `pwd` antes de comando que apaga; desconfiar de teste verde sem medição).
  A seção "O que o GitHub faz sozinho" foi refeita: os testes rodáveis viraram o repositório central
  **`PrixBin14/qualidade-prixbin`** e cada site agora chama o workflow em ~22 linhas.
  Resultado da rodada: 9 páginas sem violação no axe, SSL Labs A+, PageSpeed 98/100/100 no celular e
  99/100/100 no computador (SEO 69 nos dois, pelo `noindex` proposital de demonstração).
- **v2 · 04/12/2026** — unificação dos três documentos num só. Camadas A–G mantidas e reorganizadas com
  as colunas *Quando*, *Nível* e *Onde*, que absorvem os níveis "mínimo/recomendado" do antigo `PADRAO.md`
  e a tabela de scripts do antigo `LEIA-ME.md`. Verificações novas: A9, B1b, C8, C9, C10, C11, D5, D6, D7,
  E9, E10, F8, G8, G9, G10, G11. Novo script `extras-paginas.js`. Correção do falso positivo de `alt`
  no `seo-paginas.js`. Nova seção "Modo demonstração". Rodado no site demonstrativo da SpeedPrint.
- **v1 · 02/12/2026** — criado e rodado pela 1ª vez no prixebin.com.br
  (relatório em `testes/relatorio-prixebin-2026-12-02.md`).
