# ft_printf

Una reimplementación de la función `printf` de la biblioteca estándar de C, desarrollada como parte del currículo de **42 Barcelona**.

---

## Conversiones Soportadas

| Especificador | Descripción |
|---------------|-------------|
| `%c` | Carácter único |
| `%s` | Cadena de texto |
| `%d` | Entero decimal con signo |
| `%i` | Entero en base 10 |
| `%u` | Entero decimal sin signo |
| `%x` | Entero hexadecimal sin signo (minúsculas) |
| `%X` | Entero hexadecimal sin signo (mayúsculas) |
| `%p` | Dirección de puntero en hexadecimal |
| `%%` | Signo de porcentaje literal |

---

## Funciones

### `ft_printf`

Función principal. Recorre la cadena de formato y delega cada especificador de conversión al manejador correspondiente. Devuelve `-1` si la cadena de formato es `NULL` o si se encuentra un especificador inválido.

```c
int ft_printf(const char *format, ...);
```

| | |
|---|---|
| **Parámetros** | `format` — cadena de formato; argumentos variádicos correspondientes a los especificadores |
| **Retorno** | Número de caracteres impresos, o `-1` en caso de error |

---

### `ft_putchar`

Escribe un único carácter en la salida estándar usando `write`.

```c
int ft_putchar(char c);
```

| | |
|---|---|
| **Parámetros** | `c` — el carácter a imprimir |
| **Retorno** | Número de bytes escritos (`1`) |

---

### `ft_putstr`

Escribe una cadena en la salida estándar carácter por carácter. Imprime `(null)` si el puntero es `NULL`.

```c
int ft_putstr(const char *str);
```

| | |
|---|---|
| **Parámetros** | `str` — la cadena a imprimir |
| **Retorno** | Número de caracteres impresos |

---

### `ft_putnbr`

Imprime un entero con signo de forma recursiva.

```c
int ft_putnbr(int n);
```

| | |
|---|---|
| **Parámetros** | `n` — el entero a imprimir |
| **Retorno** | Número de caracteres impresos |

---

### `ft_putunsigned`

Imprime un entero sin signo de forma recursiva.

```c
int ft_putunsigned(unsigned int n);
```

| | |
|---|---|
| **Parámetros** | `n` — el entero sin signo a imprimir |
| **Retorno** | Número de caracteres impresos |

---

### `ft_puthexa`

Imprime un número en hexadecimal.
Imprime `(nil)` para punteros nulos.

```c
int ft_puthexa(unsigned long n, char type);
```

| | |
|---|---|
| **Parámetros** | `n` — el valor a imprimir; `type` — `'x'`, `'X'` o `'p'` |
| **Retorno** | Número de caracteres impresos |

---

## Compilación

El proyecto genera una biblioteca estática `libftprintf.a`.

```bash
# Compilar la biblioteca
make

# Eliminar archivos objeto
make clean

# Eliminar todo (objetos + biblioteca)
make fclean

# Recompilar desde cero
make re
```

## Uso en Tu Proyecto

1. Compila la biblioteca:
   ```bash
   make
   ```

2. Incluye la cabecera y enlaza la biblioteca al compilar tu programa:
   ```bash
   cc -Wall -Wextra -Werror tu_archivo.c libftprintf.a -o tu_programa
   ```

3. Incluye la cabecera en tu archivo fuente:
   ```c
   #include "includes.h"
   ```

4. Llama a `ft_printf` igual que al `printf` estándar:
   ```c
   ft_printf("¡Hola, %s! Tienes %d años.\n", "mundo", 42);
   ```

---

*Projeto desenvolvido por [gabde-so](https://profile-v3.intra.42.fr/users/gabde-so) na [42 Barcelona](https://www.42barcelona.com/)*