<div align="center">

# 📝 ft_printf

### A reimplementation of the C standard library `printf` function, developed as part of the **42 Barcelona** curriculum

<br>

<img src="https://skillicons.dev/icons?i=c" height="48" alt="C">

![Conversions](https://img.shields.io/badge/conversions-9-brightgreen?style=flat-square)
![Functions](https://img.shields.io/badge/functions-6-blue?style=flat-square)
![Flags](https://img.shields.io/badge/gcc-Wall_Wextra_Werror-A42E2B?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)


**English** · [Português](README.pt.md) · [Español](README.es.md)

</div>

---

## 📌 Description

A reimplementation of the C standard library `printf` function, developed as part of the **42 Barcelona** curriculum.

**Language:** C

---

## 🏗️ Project structure

```bash
Printf/
│
├── includes.h        # Prototypes and standard includes
├── ft_printf.c       # ft_printf — format string parser
├── ft_print.c        # ft_putchar · ft_putstr · ft_putnbr · ft_putunsigned · ft_puthexa
├── main.c            # Tests against the original printf
├── Makefile          # all · clean · fclean · re  →  libftprintf.a
│
├── README.md         # English
├── README.es.md      # Español
└── README.pt.md      # Português
```

---

## 🔤 Supported Conversions

| Specifier | Description |
|-----------|-------------|
| `%c` | Single character |
| `%s` | String |
| `%d` | Signed decimal integer |
| `%i` | Integer in base 10 |
| `%u` | Unsigned decimal integer |
| `%x` | Unsigned hexadecimal integer (lowercase) |
| `%X` | Unsigned hexadecimal integer (uppercase) |
| `%p` | Pointer address in hexadecimal |
| `%%` | Literal percent sign |

---

## 📋 Functions

### 🎯 `ft_printf`

*Main function. Parses the format string and dispatches each conversion specifier to the appropriate handler. Returns `-1` if the format string is `NULL` or if an invalid specifier is encountered.*

```c
int ft_printf(const char *format, ...);
```

| | |
|---|---|
| **Parameters** | `format` — format string; variadic arguments matching the specifiers |
| **Returns** | Number of characters printed, or `-1` on error |

---

### 🔡 `ft_putchar`

*Writes a single character to standard output using `write`.*

```c
int ft_putchar(char c);
```

| | |
|---|---|
| **Parameters** | `c` — the character to print |
| **Returns** | Number of bytes written (`1`) |

---

### 🔠 `ft_putstr`

*Writes a string to standard output character by character. Prints `(null)` if the pointer is `NULL`.*

```c
int ft_putstr(const char *str);
```

| | |
|---|---|
| **Parameters** | `str` — the string to print |
| **Returns** | Number of characters printed |

---

### 🔢 `ft_putnbr`

*Prints a signed integer recursively.*

```c
int ft_putnbr(int n);
```

| | |
|---|---|
| **Parameters** | `n` — the integer to print |
| **Returns** | Number of characters printed |

---

### ➕ `ft_putunsigned`

*Prints an unsigned integer recursively.*

```c
int ft_putunsigned(unsigned int n);
```

| | |
|---|---|
| **Parameters** | `n` — the unsigned integer to print |
| **Returns** | Number of characters printed |

---

### 🧮 `ft_puthexa`

*Prints a number in hexadecimal. Prints `(nil)` for null pointers.*

```c
int ft_puthexa(unsigned long n, char type);
```

| | |
|---|---|
| **Parameters** | `n` — the value to print; `type` — `'x'`, `'X'`, or `'p'` |
| **Returns** | Number of characters printed |

---

## 💻 Compiling

The project builds a static library `libftprintf.a`.

```bash
# Build the library
make

# Clean object files
make clean

# Clean everything (objects + library)
make fclean

# Rebuild from scratch
make re
```

> 💡 The three flags `-Wall -Wextra -Werror` are mandatory at 42: any warning becomes a compilation error.

---

## 🚀 Using in Your Project

1. Build the library:

   ```bash
   make
   ```

2. Include the header and link against the library when compiling your program:

   ```bash
   cc -Wall -Wextra -Werror your_file.c libftprintf.a -o your_program
   ```

3. Include the header in your source file:

   ```c
   #include "includes.h"
   ```

4. Call `ft_printf` just like the standard `printf`:

   ```c
   ft_printf("Hello, %s! You are %d years old.\n", "world", 42);
   ```

---

<div align="center">

### ✨ Note

*Projeto desenvolvido por [gabde-so](https://profile-v3.intra.42.fr/users/gabde-so) na [42 Barcelona](https://www.42barcelona.com/)*


![42](https://img.shields.io/badge/42-ft__printf-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
