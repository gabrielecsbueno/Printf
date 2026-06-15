# ft_printf

Uma reimplementação da função `printf` da biblioteca padrão C, desenvolvida como parte do currículo da **42 Barcelona**.

---

## Conversões Suportadas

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

## Funções

### `ft_printf`

Função principal. Percorre a string de formato e despacha cada especificador de conversão para o handler correspondente. Retorna `-1` se a string de formato for `NULL` ou se um especificador inválido for encontrado.

```c
int ft_printf(const char *format, ...);
```

| | |
|---|---|
| **Parâmetros** | `format` — string de formato; argumentos variádicos correspondentes aos especificadores |
| **Retorno** | Número de caracteres impressos, ou `-1` em caso de erro |

---

### `ft_putchar`

Escreve um único caractere na saída padrão usando `write`.

```c
int ft_putchar(char c);
```

| | |
|---|---|
| **Parâmetros** | `c` — o caractere a ser impresso |
| **Retorno** | Número de bytes escritos (`1`) |

---

### `ft_putstr`

Escreve uma string na saída padrão caractere por caractere. Imprime `(null)` se o ponteiro for `NULL`.

```c
int ft_putstr(const char *str);
```

| | |
|---|---|
| **Parâmetros** | `str` — a string a ser impressa |
| **Retorno** | Número de caracteres impressos |

---

### `ft_putnbr`

Imprime um inteiro com sinal de forma recursiva.

```c
int ft_putnbr(int n);
```

| | |
|---|---|
| **Parâmetros** | `n` — o inteiro a ser impresso |
| **Retorno** | Número de caracteres impressos |

---

### `ft_putunsigned`

Imprime um inteiro sem sinal de forma recursiva.

```c
int ft_putunsigned(unsigned int n);
```

| | |
|---|---|
| **Parâmetros** | `n` — o inteiro sem sinal a ser impresso |
| **Retorno** | Número de caracteres impressos |

---

### `ft_puthexa`

Imprime um número em hexadecimal.
Imprime `(nil)` para ponteiros nulos.

```c
int ft_puthexa(unsigned long n, char type);
```

| | |
|---|---|
| **Parâmetros** | `n` — o valor a ser impresso; `type` — `'x'`, `'X'` ou `'p'` |
| **Retorno** | Número de caracteres impressos |

---

## Compilando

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

## Usando no Seu Projeto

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

*Projeto desenvolvido por [gabde-so](https://profile-v3.intra.42.fr/users/gabde-so) na [42 Barcelona](https://www.42barcelona.com/)*