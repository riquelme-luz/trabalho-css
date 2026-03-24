# Conceitos de CSS

## CSS Interno
O CSS interno é aquele que fica dentro do próprio arquivo HTML, utilizando a tag <style> dentro do <head>. Ele serve para estilizar apenas aquela página.

Exemplo:
<style>
  p {
    color: blue;
  }
</style>

## CSS Externo
O CSS externo é feito em um arquivo separado (ex: style.css) e ligado ao HTML usando a tag <link>. Ele permite reutilizar o estilo em várias páginas.

Exemplo:
<link rel="stylesheet" href="style.css">

---

## Seletores CSS

Os seletores são usados para escolher quais elementos do HTML serão estilizados.

### 1. Seletor de elemento
Seleciona todos os elementos de um tipo.

Exemplo:
p {
  color: red;
}

### 2. Seletor de classe
Seleciona elementos com uma classe específica.

Exemplo:
.texto {
  color: green;
}

### 3. Seletor de ID
Seleciona um único elemento com um ID.

Exemplo:
#titulo {
  color: blue;
}

### 4. Seletor universal
Seleciona todos os elementos da página.

Exemplo:
* {
  margin: 0;
}

### 5. Seletor descendente
Seleciona elementos dentro de outros elementos.

Exemplo:
div p {
  color: purple;
}
