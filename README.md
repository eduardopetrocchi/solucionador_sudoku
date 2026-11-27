# Solucionador de Sudoku

Solucionador de Sudoku em Python usando o algoritmo de backtracking.

## Como usar

1. Clone o repositório:

```bash
git clone https://github.com/eduardopetrocchi/solucionador_sudoku.git
cd solucionador_sudoku
```

2. Execute o script:

```bash
python solucionador_sudoku.py
```

## Dependências

Nenhuma dependência externa — apenas a biblioteca padrão do Python.

## Exemplo de uso

```python
sudoku_example = [
    [8, 0, 0, 0, 0, 0, 0, 0, 0],
    [0, 0, 3, 6, 0, 0, 0, 0, 0],
    [0, 7, 0, 0, 9, 0, 2, 0, 0],
    [0, 5, 0, 0, 0, 7, 0, 0, 0],
    [0, 0, 0, 0, 4, 5, 7, 0, 0],
    [0, 0, 0, 1, 0, 0, 0, 3, 0],
    [0, 0, 1, 0, 0, 0, 0, 6, 8],
    [0, 0, 8, 5, 0, 0, 0, 1, 0],
    [0, 9, 0, 0, 0, 0, 4, 0, 0],
]

print(resolver_sudoku(sudoku_example))
print(sudoku_example)
```

## Contribuições

Contribuições são bem-vindas! Abra uma issue ou envie um pull request.

## Licença

Distribuído sob a [MIT License](LICENSE).

## Autor

[Eduardo Petrocchi](https://github.com/eduardopetrocchi)
