# Guia de Blindagem e Testes: `<iframe>`, `<script>` e Widgets

Este material reúne boas práticas de segurança (defesa em camadas) para aplicações que utilizam `<iframe>`, `<script>` e **Widgets**, além de um roteiro de testes práticos para validar cada proteção.

## 1. Boas Práticas de Blindagem (Defesa em Camadas)

### 1.1. Content Security Policy (CSP) rigorosa

* Prefira usar **`nonce`** por requisição ou **hashes** para scripts legítimos em vez de liberar `'unsafe-inline'`.
* Restrinja as origens permitidas para scripts (`script-src`) e para frames embutidos (`frame-src`).
* Controle quais sites podem embutir a sua aplicação usando **`frame-ancestors`** (ex.: `frame-ancestors 'none'` ou domínios autorizados).
* Bloqueie plugins legados e sequestro de URLs relativas com `object-src 'none'` e `base-uri 'none'`.

Exemplo de cabeçalho HTTP base:

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-GERADO_NO_SERVIDOR'; frame-src https://parceiro-confiavel.com; frame-ancestors 'none'; object-src 'none'; base-uri 'none';
```

### 1.2. Subresource Integrity (SRI) para scripts externos estáticos

* Sempre que carregar bibliotecas ou scripts estáticos de CDNs/terceiros via `<script src="...">`, inclua os atributos `integrity` e `crossorigin="anonymous"`.
* Se o arquivo externo for adulterado, o navegador bloqueia a execução imediatamente.

Exemplo:

```html
<script
  src="https://cdn.exemplo.com/biblioteca.min.js"
  integrity="sha384-HASH_SHA384_DO_ARQUIVO"
  crossorigin="anonymous"
  defer>
</script>
```

### 1.3. Isolamento de Widgets com `<iframe>` e `sandbox`

* Para widgets de terceiros ou de menor confiança, isole o conteúdo dentro de um `<iframe>` utilizando o atributo `sandbox` com o **menor privilégio necessário**.
* **Atenção:** Evite combinar `allow-scripts` e `allow-same-origin` no mesmo `<iframe>` de origem não confiável, pois essa combinação anula grande parte do isolamento.

Exemplo restritivo:

```html
<iframe
  src="https://widget.parceiro.com/embed"
  sandbox="allow-scripts allow-forms"
  referrerpolicy="strict-origin-when-cross-origin"
  loading="lazy"
  title="Widget de atendimento">
</iframe>
```

### 1.4. Contrato estrito no `window.postMessage`

* Quando a página hospedeira e o `<iframe>` precisarem trocar mensagens:
  * **No envio:** especifique a origem exata de destino em vez de usar `"*"`.
  * **No recebimento:** valide **sempre** `event.origin` contra uma lista exata de origens permitidas, confira `event.source` quando aplicável e valide o esquema dos dados (`type` e campos esperados).

Exemplo seguro de listener:

```javascript
const ORIGENS_PERMITIDAS = new Set(["https://widget.parceiro.com"]);

window.addEventListener("message", (event) => {
  if (!ORIGENS_PERMITIDAS.has(event.origin)) {
    return;
  }

  const dados = event.data;
  if (!dados || typeof dados !== "object" || dados.type !== "ATUALIZAR_ALTURA") {
    return;
  }

  const altura = Number(dados.height);
  if (Number.isFinite(altura) && altura > 0 && altura <= 2000) {
    // Aplica somente o comportamento esperado e validado
  }
});
```

### 1.5. Proteção de Sessão, Tokens e DOM Sinks

* Configure cookies de autenticação com **`HttpOnly`**, **`Secure`** e **`SameSite`** (`Lax` ou `Strict`) para impedir leitura via JavaScript em caso de XSS.
* Nunca passe tokens de sessão ou dados sensíveis na query string da URL do `<iframe>` (pois ficam expostos em histórico, logs e `Referer`).
* Evite inserir dados vindos de URL, formulários ou `postMessage` diretamente em `innerHTML`, `outerHTML`, `document.write()` ou `eval()`. Prefira `textContent` ou sanitização dedicada quando HTML for indispensável.

### 1.6. Resiliência e Performance

* Carregue scripts não críticos com `defer` ou `async` para não bloquear a renderização da página.
* Defina timeouts e tratamento de erro para que uma falha ou lentidão em um widget externo não trave o fluxo principal do usuário.

---

## 2. Roteiro de Testes Práticos para Validar a Blindagem

> **Importante:** Execute os testes abaixo apenas em ambientes locais, de desenvolvimento ou de homologação devidamente autorizados.

### 2.1. Auditoria de Cabeçalhos e CSP (DevTools)

1. Abra o navegador e acesse **DevTools (`F12`) -> aba Network**.
2. Selecione a requisição principal do documento HTML e confira os **Response Headers**:
   * Presença de `Content-Security-Policy`.
   * Presença de `X-Frame-Options` (quando aplicável para compatibilidade) e diretiva `frame-ancestors` na CSP.
3. Em ambiente de teste, tente injetar temporariamente um `<script>` inline sem `nonce` ou um `<iframe>` de domínio não autorizado e confirme na aba **Console** que o navegador bloqueia o recurso por violação de CSP.

### 2.2. Teste Anti-Clickjacking

1. Crie um arquivo HTML local simples (`teste-clickjacking.html`):

   ```html
   <!DOCTYPE html>
   <html lang="pt-BR">
   <body>
     <h1>Teste de Embutimento</h1>
     <iframe src="https://SEU-AMBIENTE-DE-TESTE.com" width="800" height="600"></iframe>
   </body>
   </html>
   ```

2. Abra o arquivo no navegador.
3. **Resultado esperado:** O navegador recusa renderizar a página dentro do `<iframe>` e registra o bloqueio no Console (`Refused to display ... in a frame`).

### 2.3. Teste de Isolamento de `sandbox` e Abuso de `postMessage`

1. Abra a página que hospeda o widget em `<iframe>` com `sandbox`.
2. Verifique no Console se o código dentro do `<iframe>` **não** consegue acessar `window.parent.document` ou cookies da página pai (deve gerar erro de segurança/origem).
3. No Console da página hospedeira, simule mensagens malformadas ou de origem não autorizada:

   ```javascript
   window.postMessage({ type: "ACAO_NAO_AUTORIZADA", html: "<img src=x onerror=alert(1)>" }, "*");
   ```

4. **Resultado esperado:** O listener ignora a mensagem sem alterar o DOM nem executar ações inesperadas.

### 2.4. Teste de XSS Reflexivo e DOM-based

1. Identifique campos de busca, parâmetros de URL, inputs de widgets e mensagens recebidas.
2. Insira uma prova de conceito benigna (ex.: `"><img src=x onerror=console.log('xss-test')>`).
3. **Resultado esperado:** O payload é exibido como texto literal (escapado) na interface ou bloqueado pela CSP, sem nenhuma execução registrada no Console.

### 2.5. Teste de Integridade (SRI) e Resiliência de Rede

1. **SRI:** Em ambiente de homologação, altere 1 caractere no arquivo JS servido ou no hash `integrity` da tag `<script>` e recarregue a página.
   * **Resultado esperado:** O navegador bloqueia o carregamento do script por falha na verificação de integridade.
2. **Falha de terceiro:** Na aba **Network** do DevTools, bloqueie o domínio do widget (*Block request domain*) ou ative *Slow 3G* e recarregue a página.
   * **Resultado esperado:** A página principal continua funcional e exibe um estado de fallback limpo onde o widget deveria aparecer.

---

## 3. Checklist Rápido de Revisão antes de Publicar

* [ ] Cabeçalho `Content-Security-Policy` ativo e sem `'unsafe-inline'` desnecessário.
* [ ] `frame-ancestors` configurado para evitar clickjacking.
* [ ] Scripts externos estáticos protegidos com SRI (`integrity` + `crossorigin`).
* [ ] Widgets de terceiros isolados em `<iframe>` com `sandbox` mínimo.
* [ ] Listeners de `postMessage` validando `event.origin` e formato da mensagem.
* [ ] Cookies de sessão com `HttpOnly`, `Secure` e `SameSite`.
* [ ] Entradas dinâmicas tratadas sem uso inseguro de `innerHTML` ou `eval`.