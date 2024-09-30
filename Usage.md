# Operations

In terms of supported operations, the library supports most common operations on scalars, vectors and matrices and implements some special operations for numerical derivatives, numerical integrals and equation solving.

The following is a list of all operations with a short explanation:

a+b: Add two scalars, vectors, or matrices\
a-b: Subtract two scalars, vectors, or matrices\
a&b: Add and subtract two scalars, vectors or matrices (This allows for ±√)\
a\*b: Multiply a scalar, vector or matrix with each other (Dotproduct, Matrix multiplication, Scalar multiplication, ...)\
a/b: Divide two scalars or a vector or matrix with a scalar\
A#B: Calculate the cross product, only works with dim(V) <= 3. When dim(V) < 3 the vector gets augmented with zeros.\
3a: Hidden multiplication between scalar and variable or parentheses\
a^b: Take a scalar to the power of another scalar using "^" (a^b)\
A?a: Index into vector using "?" (e.g. \[3, 5, 7\]?1 = 5)\
sin(a): Calculate the sin of a scalar\
cos(a): Calculate the cos of a scalar\
tan(a): Calculate the tan of a scalar\
abs(a): Calculate the absolute value of a scalar or a vector (length of the vector)\
sqrt(a): Calculate the square root of a scalar\
root(a, n): Calculate the nth root of a scalar\
ln(a): Calculate the natural log of a scalar\
arcsin(a): Calculate the arcsin of a scalar\
arccos(a): Calculate the arccos of a scalar\
arctan(a): Calculate the arctan of a scalar


D(f, n, m): Calculate the derivative of a function f in respect to n at a value m\
I(f, n, a, b): Calculate the integral of a function f in respect to n with the bounds a and b\
eq(eq_1, eq_2, eq_3, ..., x, y, z, ...): Solve the given equation(s) in terms of the given variable(s)

**For example:**

```
3+4 = 7
3&sqrt(9) = {0, 6}
[3, 2, 1]?0 = 3
sin(0) = 0
[3, 1, 6]*[2, 7, 1] = 19
eq(x^2 = 9, x) = {3, -3}
```

# Scalars, Vectors, Matrices and Lists

Vectors and Matrices are written in square brackets (e.g. \[3, 4, 5\] and \[\[3, 4, 5\], \[6, 2, 3\], \[2, 1, 9\]\]). Matrices are by default column major. This behavior can however be changed by enabling the feature "row-major" in Cargo.toml. Both Vectors and Matrices also allow for calculations as their entries (e.g. \[3/2, 7*2, sqrt(9)\]).

The evaluator function always evaluates an AST in terms of multiple values. If for example an equation solver process returns two distinct results the evaluator will continue to apply all following operations on both results and return those results. You can also add multiple values manually by constructing a list of values (e.g. {3, 4, 5}).

As an example of the multiple values approach of the evaluator, consider the following expression: 3+{3, 2, 1}. For each entry in the list the evaluator will add 3. The results will therefore be: {6, 5, 4}.

If vectors or matrices contain entries with multiple values all possible combinations (cartesian product) of these values within the vector will be used for the next operation (e.g. \[{1, 2}, {4, 2}, 0\] = {\[1, 4, 0\], \[1, 2, 0\], \[2, 4, 0\], \[2, 2, 0\]}).

# Variables and custom functions

The evaluator also allows for user defined variables and functions to be used during evaluation. Variables and functions can be defined using any name, as long as the name fulfills some rules (For more information on those rules, please take a look at docs.rs (Variable)). Note that the functions defined as operations take priority over user defined functions (although naming your function "sin" is valid, the operation "sin" will take priority).

Functions and Variables are bundled into a context. A corresponding code example would be:

```rust
let mut context = Context::default();
context.add_var(&Variable::new("x", vec![Value::Scalar(3.)]));
```

Apart from pi and e, which are given by Context::default, the context now also contains the variable x with the value 3.

# LaTeX

The library provides the functionality to convert pretty much any result, be it a parsed expression (AST) or the actual results of an evaluation to a latex string. It will use the appropriate latex symbols for all operations.

The library also provides a convenient enum, in which all information of an evaluation or function definition is saved. By iterating over a vector of this enum you can build entire latex documents containing all your mathematical steps with minimal code.

```rust
let step = Step::Calc { term: parsed_expr, result: res, variable_save: Some("x".to_string()) };
```

If you also want to render the latex string into a PNG, SVG or a PDF you can enable the "output" feature in Cargo.toml. This will add some external libraries and helper functions, which are used to render a latex string.

# Crate features

The features "output" and "row-major" have already been discussed in the above sections. The feature doc-images is just for documentation purposes and should not be enabled by the end user. The feature "high-prec" defines the precision of the library as follows:

When "high-prec" is enabled the library will use a precision of 13, rather than a precision of 8. The precision refers to the precision of newtons method for equation solving in number of decimal places. The latex and string outputs are always rounded to a precision 2 lower than the one that is defined.

Note that if you do not enable the feature "output" the library will not use any external dependencies.
