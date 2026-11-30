<div align="center">

# 📝 ft_printf

### Uma reimplementação da função `printf` da biblioteca padrão C, desenvolvida como parte do currículo da **42 Barcelona**

<br>

<img src="https://skillicons.dev/icons?i=c" height="48" alt="C">

![Conversões](https://img.shields.io/badge/convers%C3%B5es-9-brightgreen?style=flat-square)
![Funções](https://img.shields.io/badge/fun%C3%A7%C3%B5es-6-blue?style=flat-square)
![Flags](https://img.shields.io/badge/gcc-Wall_Wextra_Werror-A42E2B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)


**Português** · [English](README.md) · [Español](README.es.md)

</div>

---

## 📌 Descrição

Uma reimplementação da função `printf` da biblioteca padrão C, desenvolvida como parte do currículo da **42 Barcelona**.

**Linguagem:** C

---

## 🏗️ Estrutura do projeto

```bash
Printf/
│
├── includes.h        # Protótipos das funções e includes
├── ft_printf.c       # ft_printf — parser da string de formato
├── ft_print.c        # ft_putchar · ft_putstr · ft_putnbr · ft_putunsigned · ft_puthexa
├── main.c            # Testes comparando com o printf original
├── Makefile          # all · clean · fclean · re  →  libftprintf.a
│
├── README.md         # English
├── README.es.md      # Español
└── README.pt.md      # Português
```

---

## 🔤 Conversões Suportadas

| Especificador | Descrição |
|---------------|-----------|
| `%c` | Caractere único |
| `%s` | String |
| `%d` | Inteiro decimal com sinal |
| `%i` | Inteiro na base 10 |
| `%u` | Inteiro decimal sem sinal |
| `%x` | Inteiro hexadecimal sem sinal (minúsculas) |
| `%X` | Inteiro hexadecimal sem sinal (maiúsculas) |
| `%p` | Endereço de ponteiro em hexadecimal |
| `%%` | Sinal de porcentagem literal |

---

## 📋 Funções

### 🎯 `ft_printf`

*Função principal. Percorre a string de formato e despacha cada especificador de conversão para o handler correspondente. Retorna `-1` se a string de formato for `NULL` ou se um especificador inválido for encontrado.*

```c
int ft_printf(const char *format, ...);
```

| | |
|---|---|
| **Parâmetros** | `format` — string de formato; argumentos variádicos correspondentes aos especificadores |
| **Retorno** | Número de caracteres impressos, ou `-1` em caso de erro |

---

### 🔡 `ft_putchar`

*Escreve um único caractere na saída padrão usando `write`.*

```c
int ft_putchar(char c);
```

| | |
|---|---|
| **Parâmetros** | `c` — o caractere a ser impresso |
| **Retorno** | Número de bytes escritos (`1`) |

---

### 🔠 `ft_putstr`

*Escreve uma string na saída padrão caractere por caractere. Imprime `(null)` se o ponteiro for `NULL`.*

```c
int ft_putstr(const char *str);
```

| | |
|---|---|
| **Parâmetros** | `str` — a string a ser impressa |
| **Retorno** | Número de caracteres impressos |

---

### 🔢 `ft_putnbr`

*Imprime um inteiro com sinal de forma recursiva.*

```c
int ft_putnbr(int n);
```

| | |
|---|---|
| **Parâmetros** | `n` — o inteiro a ser impresso |
| **Retorno** | Número de caracteres impressos |

---

### ➕ `ft_putunsigned`

*Imprime um inteiro sem sinal de forma recursiva.*

```c
int ft_putunsigned(unsigned int n);
```

| | |
|---|---|
| **Parâmetros** | `n` — o inteiro sem sinal a ser impresso |
| **Retorno** | Número de caracteres impressos |

---

### 🧮 `ft_puthexa`

*Imprime um número em hexadecimal. Imprime `(nil)` para ponteiros nulos.*

```c
int ft_puthexa(unsigned long n, char type);
```

| | |
|---|---|
| **Parâmetros** | `n` — o valor a ser impresso; `type` — `'x'`, `'X'` ou `'p'` |
| **Retorno** | Número de caracteres impressos |

---

## 💻 Compilando

O projeto gera uma biblioteca estática `libftprintf.a`.

```bash
# Compilar a biblioteca
make

# Remover arquivos objeto
make clean

# Remover tudo (objetos + biblioteca)
make fclean

# Recompilar tudo do zero
make re
```

> 💡 As três flags `-Wall -Wextra -Werror` são obrigatórias na 42: qualquer warning vira erro de compilação.

---

## 🚀 Usando no Seu Projeto

1. Compile a biblioteca:

   ```bash
   make
   ```

2. Inclua o header e vincule a biblioteca ao compilar seu programa:

   ```bash
   cc -Wall -Wextra -Werror seu_arquivo.c libftprintf.a -o seu_programa
   ```

3. Inclua o header no seu arquivo fonte:

   ```c
   #include "includes.h"
   ```

4. Chame `ft_printf` como o `printf` padrão:

   ```c
   ft_printf("Olá, %s! Você tem %d anos.\n", "mundo", 42);
   ```

---

<div align="center">

### ✨ Nota

*Projeto desenvolvido por [gabde-so](https://profile-v3.intra.42.fr/users/gabde-so) na [42 Barcelona](https://www.42barcelona.com/)*


![42](https://img.shields.io/badge/42-ft__printf-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
