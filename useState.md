
# 🧠 `useState` no React

O `useState` é um **hook** do React que permite adicionar **estado** a componentes funcionais.

---

## 📦 Importação

```javascript
import { useState } from 'react';
```

---

## ⚙️ Como funciona?

Você usa `useState` para **criar uma variável de estado** e uma função para atualizá-la. A sintaxe básica é:

```javascript
const [valor, setValor] = useState(valorInicial);
```

- `valor` é o **estado atual**.
- `setValor` é a **função usada para atualizar o estado**.
- `valorInicial` é o **valor inicial do estado**.

---

## 🧪 Exemplo Prático

```jsx
import React, { useState } from 'react';

function Contador() {
  const [contador, setContador] = useState(0);

  return (
    <div>
      <p>Você clicou {contador} vezes</p>
      <button onClick={() => setContador(contador + 1)}>
        Clique aqui
      </button>
    </div>
  );
}

export default Contador;
```

---

## 🔁 Atualizando o estado

- Sempre use a função `setValor` para alterar o estado.
- Evite modificar o estado diretamente (ex: `contador++`).

---

## 📌 Observações

- Cada chamada de `useState` **mantém seu próprio valor de estado**.
- O `useState` **não faz merge** automático de objetos (como em classes). Se for usar um objeto, você deve fazer o merge manual:

```jsx
const [usuario, setUsuario] = useState({ nome: '', idade: 0 });

// Atualizando apenas o nome
setUsuario(prev => ({ ...prev, nome: 'Alice' }));
```

---

## 🧠 Quando usar?

- Quando você precisa que a interface reaja a mudanças de valores.
- Em formulários, contadores, alternadores (switches), visibilidade de elementos etc.

---

## 📚 Leitura complementar

- [Documentação oficial do React – useState](https://react.dev/reference/react/useState)
- [Hooks do React](https://react.dev/learn/state-a-components-memory)
