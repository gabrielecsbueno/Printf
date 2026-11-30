<div align="center">

# 📝 ft_printf

### Una reimplementación de la función `printf` de la biblioteca estándar de C, desarrollada como parte del currículo de **42 Barcelona**

<br>

<img src="https://skillicons.dev/icons?i=c" height="48" alt="C">

![Conversiones](https://img.shields.io/badge/conversiones-9-brightgreen?style=flat-square)
![Funciones](https://img.shields.io/badge/funciones-6-blue?style=flat-square)
![Flags](https://img.shields.io/badge/gcc-Wall_Wextra_Werror-A42E2B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)


**Español** · [English](README.md) · [Português](README.pt.md)

</div>

---

## 📌 Descripción

Una reimplementación de la función `printf` de la biblioteca estándar de C, desarrollada como parte del currículo de **42 Barcelona**.

**Lenguaje:** C

---

## 🏗️ Estructura del proyecto

```bash
Printf/
│
├── includes.h        # Prototipos de las funciones e includes
├── ft_printf.c       # ft_printf — parser de la cadena de formato
├── ft_print.c        # ft_putchar · ft_putstr · ft_putnbr · ft_putunsigned · ft_puthexa
├── main.c            # Pruebas comparando con el printf original
├── Makefile          # all · clean · fclean · re  →  libftprintf.a
│
├── README.md         # English
├── README.es.md      # Español
└── README.pt.md      # Português
```

---

## 🔤 Conversiones Soportadas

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

## 📋 Funciones

### 🎯 `ft_printf`

*Función principal. Recorre la cadena de formato y delega cada especificador de conversión al manejador correspondiente. Devuelve `-1` si la cadena de formato es `NULL` o si se encuentra un especificador inválido.*

```c
int ft_printf(const char *format, ...);
```

| | |
|---|---|
| **Parámetros** | `format` — cadena de formato; argumentos variádicos correspondientes a los especificadores |
| **Retorno** | Número de caracteres impresos, o `-1` en caso de error |

---

### 🔡 `ft_putchar`

*Escribe un único carácter en la salida estándar usando `write`.*

```c
int ft_putchar(char c);
```

| | |
|---|---|
| **Parámetros** | `c` — el carácter a imprimir |
| **Retorno** | Número de bytes escritos (`1`) |

---

### 🔠 `ft_putstr`

*Escribe una cadena en la salida estándar carácter por carácter. Imprime `(null)` si el puntero es `NULL`.*

```c
int ft_putstr(const char *str);
```

| | |
|---|---|
| **Parámetros** | `str` — la cadena a imprimir |
| **Retorno** | Número de caracteres impresos |

---

### 🔢 `ft_putnbr`

*Imprime un entero con signo de forma recursiva.*

```c
int ft_putnbr(int n);
```

| | |
|---|---|
| **Parámetros** | `n` — el entero a imprimir |
| **Retorno** | Número de caracteres impresos |

---

### ➕ `ft_putunsigned`

*Imprime un entero sin signo de forma recursiva.*

```c
int ft_putunsigned(unsigned int n);
```

| | |
|---|---|
| **Parámetros** | `n` — el entero sin signo a imprimir |
| **Retorno** | Número de caracteres impresos |

---

### 🧮 `ft_puthexa`

*Imprime un número en hexadecimal. Imprime `(nil)` para punteros nulos.*

```c
int ft_puthexa(unsigned long n, char type);
```

| | |
|---|---|
| **Parámetros** | `n` — el valor a imprimir; `type` — `'x'`, `'X'` o `'p'` |
| **Retorno** | Número de caracteres impresos |

---

## 💻 Compilación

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

> 💡 Las tres flags `-Wall -Wextra -Werror` son obligatorias en 42: cualquier warning se convierte en error de compilación.

---

## 🚀 Uso en Tu Proyecto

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

<div align="center">

### ✨ Nota

*Projeto desenvolvido por [gabde-so](https://profile-v3.intra.42.fr/users/gabde-so) na [42 Barcelona](https://www.42barcelona.com/)*


![42](https://img.shields.io/badge/42-ft__printf-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
