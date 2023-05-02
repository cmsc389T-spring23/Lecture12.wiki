# Documentation

## `public float multiply(float a, float b)`

Multiply 2 floats together.

 * **Parameters:**
   * `a` — first factor
   * `b` — second factor
 * **Returns:** the product of a and b

## `public float divide(float a, float b)`

Divide 2 floats.

 * **Parameters:**
   * `a` — dividend
   * `b` — divisor
 * **Returns:** the quotient of a and b
 * **Deprecated**

## `public float divide(float a, float b, float e)`

Safely divide 2 floats. The epsilon parameter is used as a replacement for the divisor when the divisor is 0.

 * **Parameters:**
   * `a` — dividend
   * `b` — divisor
   * `e` — epsilon
 * **Returns:** the quotient of a and b

## `public String mathString(float a, float b, String op)`

Get a String that represents the provided formula.

 * **Parameters:**
   * `a` — first variable
   * `b` — second variable
   * `op` — operator (multiply or divide)
 * **Returns:** representation of the formula
 * **See also:** printMath

## `public void printMath(float a, float b, String op)`

Print a String that represents the provided formula.

 * **Parameters:**
   * `a` — first variable
   * `b` — second variable
   * `op` — operator (multiply or divide)
 * **See also:** mathString