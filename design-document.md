# Nabla.nvim : Design document

## Purpose

nabla.nvim is a Neovim plugin which generates ASCII art representation of scientific formulas.

## Syntax

* It should use the LaTeX syntax. It is a standard in the field (so people using this plugin 
  probably already know LaTeX), and it provides a syntax to write scientific formulas in a variety
  of fields: mathematics, physics, chemistry,...

## Output

* It should use Unicode characters as much as possible to replicate the original notation.
* Some notation is unfortunately difficult to replicate using a text-based approach. Provide
  with the best possible approximation. For example:


![Cr2O27](https://user-images.githubusercontent.com/71877689/104757434-edc36c00-5711-11eb-9f96-b12a413e778d.png)