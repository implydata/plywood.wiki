# Expressions

Expressions are the backbone of Plywood. The basic flow is to make and expression and then hand it to Plywood to evaluate it. Expressions can be expressed as JSON or composed via the provided operands.

## Creating expressions

The typical flow for creating and expression is by utilizing one of the atomic constructs and then chaining multiple actions on top of it.

<a name="dollar" href="#dollar">#</a> **$**(*name*)

Will create a reference expression to name

## Composing expressions

<a name="apply" href="#apply">#</a> **apply**(name: string, ex: any)

Apply an expression to every datum in the expression dataset.

