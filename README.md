# Predicta Pay — Painel de Previsão de Caixa

Tela do projeto **Fintech Predicta Pay**, desenvolvida para a atividade *"Muito estilo sem sofrimento e Rede Social dos Desenvolvedores"* (FIAP).

O painel mostra o saldo atual, entradas e saídas previstas, risco de saldo negativo, gráfico de previsão de fluxo de caixa, alertas inteligentes, clientes em risco de inadimplência e pontualidade de pagamentos.

## Tecnologias
- HTML5 (arquivo `index.html`)
- CSS gerado com **Tailwind CSS v4** (arquivo `css/styles.css`)
- Sem JavaScript
- Layout responsivo (desktop e mobile)

## Como abrir
Basta abrir o arquivo **`index.html`** no navegador. O CSS já está compilado em `css/styles.css`, então não precisa de internet nem de instalação.

## Como recompilar o CSS (opcional)
```bash
npm install
npm run build:css
```
O código-fonte do CSS fica em `src/input.css`.

## Estrutura
```
index.html        # página
css/styles.css    # CSS final (Tailwind compilado)
src/input.css     # fonte do Tailwind e identidade visual
package.json      # script de build
```

Autor: Leandro Peixoto do Nascimento Simões
