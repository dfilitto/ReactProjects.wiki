
# 📦 Props no React

## O que são "props"?

**Props** (abreviação de *properties*) são a principal forma de **passar dados de um componente pai para um componente filho** no React. Elas funcionam como parâmetros de funções em JavaScript.

---

## Por que usar props?

- Tornam os componentes **reutilizáveis e dinâmicos**.
- Permitem a **comunicação entre componentes**.
- Ajudam a **organizar e dividir responsabilidades** na aplicação.

---

## Como usar props

### 1. Passando props

```jsx
function App() {
  return <Saudacao nome="Maria" />;
}
```

### 2. Acessando props

```jsx
function Saudacao(props) {
  return <h1>Olá, {props.nome}!</h1>;
}
```

### 3. Usando desestruturação

```jsx
function Saudacao({ nome }) {
  return <h1>Olá, {nome}!</h1>;
}
```

---

## Exemplo completo

```jsx
function Cartao({ titulo, conteudo }) {
  return (
    <div className="cartao">
      <h2>{titulo}</h2>
      <p>{conteudo}</p>
    </div>
  );
}

function App() {
  return (
    <div>
      <Cartao titulo="Bem-vindo!" conteudo="Este é um componente reutilizável." />
      <Cartao titulo="Outro Cartão" conteudo="Podemos mudar o conteúdo usando props." />
    </div>
  );
}
```

---

## Props são **somente leitura**

Você **não pode alterar** o valor de uma prop dentro do componente filho. Se precisar modificar dados, use **estado (`useState`)** ou **comunique-se com o componente pai** via callbacks.

---

## Dicas

- Use props para **dados imutáveis**.
- Para dados que podem mudar, combine com **estado local**.
- Utilize **prop-types** (ou TypeScript) para documentar e validar as props.

---

## Recursos adicionais

- [Documentação oficial do React sobre props](https://react.dev/learn/passing-props-to-a-component)
