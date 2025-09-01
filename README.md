# 📘 Documentação: `for...of` loop no JavaScript

## ✅ O que é o `for...of`?

O `for...of` é uma estrutura de repetição do JavaScript que permite **percorrer elementos de objetos iteráveis**, como:

* **Arrays**
* **Strings**
* **Map**
* **Set**
* Outros objetos que implementem um iterador

Ele é usado quando você **quer acessar diretamente os valores** dos elementos, sem se preocupar com índices.

---

## 📝 Sintaxe

```js
for (variavel of iteravel) {
  // código a ser executado a cada iteração
}
```

* **variavel** → recebe, a cada loop, o valor do elemento atual.
* **iteravel** → é o objeto que você quer percorrer (array, string, etc).

---

## 📌 Exemplos práticos

### 1. Percorrendo um array

```js
const frutas = ["maçã", "banana", "uva"];

for (const fruta of frutas) {
  console.log(fruta);
}
```

🔎 Saída:

```
maçã
banana
uva
```

---

### 2. Percorrendo uma string

```js
const palavra = "JS";

for (const letra of palavra) {
  console.log(letra);
}
```

🔎 Saída:

```
J
S
```

---

### 3. Usando com `Set`

Um **Set** não permite valores repetidos.

```js
const numeros = new Set([1, 2, 3, 3, 4]);

for (const numero of numeros) {
  console.log(numero);
}
```

🔎 Saída:

```
1
2
3
4
```

---

### 4. Usando com `Map`

Um **Map** armazena pares `chave → valor`.

```js
const usuarios = new Map([
  ["id1", "Maria"],
  ["id2", "João"],
]);

for (const [id, nome] of usuarios) {
  console.log(id, nome);
}
```

🔎 Saída:

```
id1 Maria
id2 João
```

---

## ⚖️ Diferença entre `for...of` e `for...in`

* **`for...of`** → percorre **valores**.
* **`for...in`** → percorre **chaves/índices**.

Exemplo:

```js
const cores = ["vermelho", "verde", "azul"];

for (const cor of cores) {
  console.log(cor); // valores
}

for (const indice in cores) {
  console.log(indice); // índices
}
```

---

## 🚀 Quando usar o `for...of`?

* Quando você precisa **dos valores** diretamente.
* Quando não importa o índice/posição.
* Quando quer um código mais **limpo e legível**.

---

👉 Resumindo:
O `for...of` é perfeito para **iterar sobre coleções de dados** no JavaScript de forma simples e intuitiva.
