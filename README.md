# Arquitetura Microfrontend com Single-SPA

Neste projeto de estudo, exploramos a arquitetura **Microfrontend** utilizando a biblioteca **Single-SPA**. Essa abordagem permite dividir uma aplicação monolítica em pequenos e independentes *microfrontends*, que podem ser desenvolvidos, testados e implantados de forma autônoma.

O **Single-SPA** atua como um **orquestrador**, gerenciando a coexistência de múltiplos microfrontends em uma única página. Além dele, outras ferramentas como `create-mf-app` e **Bit.dev** (com foco em componentes reutilizáveis) também são relevantes nesse ecossistema.

---

## 📌 Principais Ferramentas e Conceitos

### Orquestradores (Root Config)

O coração da aplicação, responsável por definir rotas e gerenciar qual microfrontend deve ser exibido em cada URL. As rotas são configuradas no arquivo `microfrontend-layout.html`.

**Comando:**

```bash
create-single-spa --moduleType root-config
```

> **Observação:** Cada microfrontend deve estar em execução para que o orquestrador consiga encontrar a porta correta para a rota.

---

### Microfrontends (App Parcel)

São as *parcelas* ou pedaços da aplicação, que funcionam como aplicativos independentes.

**Comando:**

```bash
create-single-spa --moduleType app-parcel
```

---

### Módulos de Utilitários (Util Module)

Bibliotecas de funções unitárias, reutilizáveis e compartilháveis entre os microfrontends.

**Comando:**

```bash
create-single-spa --moduleType util-module
```

---

## 🔧 Exemplo Prático

Para consumir uma função como `fetchTransaction` do módulo utilitário chamado `@bytebank/util`, a importação é feita assim:

```javascript
import { fetchTransaction } from "@bytebank/util";
```

Para que o **Webpack** entenda que essa biblioteca não faz parte das dependências locais, é necessário declará-la como um `external` no arquivo `webpack.config.js`:

```javascript
merge(defaultConfig, {
  externals: ["@bytebank/util"],
});
```

---

## ✅ Benefícios da Arquitetura

* Desenvolvimento isolado de cada parte da aplicação
* Implantação independente
* Reutilização de módulos utilitários
* Coesão em um produto final mesmo com múltiplos times

---
