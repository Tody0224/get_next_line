# Get Next Line

Get Next Line é um projeto da 42 School que consiste em criar uma função capaz de retornar uma linha por vez a partir de um descritor de arquivo (`file descriptor`).

O objetivo principal é compreender:

- Leitura de arquivos com `read()`
- Gerenciamento de memória dinâmica
- Variáveis estáticas
- Manipulação de strings
- Controle de buffers

---

## Função

```c
char *get_next_line(int fd);
