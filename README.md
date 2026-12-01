# Pydoku

Sudoku in the terminal, written in Python.

Pick Easy, Medium or Hard. We make a full 9×9 solution, remove some numbers (more for harder levels) and show the grid with `tabulate`.

Enter a row, column and value to make a move. Enter 0 as the value to clear a cell. You can't change the starting numbers.

You get up to 5 hints. A hint first fixes a wrong entry if there is one, otherwise it fills the empty cell nearest the top left. If you quit, you see the solution.

## Run it

```bash
pip install tabulate
python Pydoku.py     # from the folder that has the file
```

## What we learned

Nested lists, backtracking, generating a Sudoku grid, `tabulate`, checking user input and splitting code into functions.
