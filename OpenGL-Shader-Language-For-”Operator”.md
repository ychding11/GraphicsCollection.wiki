# GLSL Operator
- There is no address-of operator nor a dereference operator. 
- There is no typecast operator.

## Constructor 
  > see Examples <sup>104/213, GLSLangSpec.4.50.pdf</sup>
  > - Constructors use the function call syntax, where the function name is a type, and the call makes an object of that type.
  > - Constructors can be used to request a data type conversion to change from one scalar type to another scalar type, or to build larger types out of smaller types, or to reduce a larger type to a smaller type.
  > - When constructors are used to convert any floating-point type to an integer type, the fractional part of the floating-point value is dropped. 
  > - It is undefined to convert a negative floating-point value to an uint.
  > - When a constructor is used to convert any integer or floating-point type to a bool, 0 and 0.0 are converted to false, and non-zero values are converted to true.
  > - Scalar constructors with non-scalar parameters can be used to take the first element from a non-scalar.
  
## Vector & Matrix Constructor  <sup>105/213, GLSLangSpec.4.50.pdf</sup>
  > - If there is a **single scalar parameter** to a **vector constructor**, it is used to initialize all components of the constructed vector to that scalar’s value.
  > - If there is a single scalar parameter to a matrix constructor, it is used to initialize all the components on the matrix’s diagonal, with the remaining components initialized to 0.0.
  > - If a matrix is constructed from a matrix, then each component (column i, row j) in the result that has a corresponding component (column i, row j) in the argument will be initialized from there.

## Vector & Matrix components  <sup>110/213, GLSLangSpec.4.50.pdf</sup>
  > - The component selection syntax allows multiple components to be selected by appending their names. `v4.rgba;`
  > - The order of the components can be different to swizzle them, or replicated as right value. `vec4 swiz= pos.wzyx;`
  > - To form an l-value, swizzling must be applied to an l-value of vector or scalar type, **contain no duplicate components**, and it results in an l-value of scalar or vector type, depending on number of components specified.
  > - Array subscripting syntax can also be applied to vectors (but not to scalars) to provide numeric indexing.
  > - The length method may be applied to vectors (but not scalars). The result is the number of components in the vector.
  > - The length method may be applied to matrices. The result is the number of columns of the matrix.
  > - The components of a matrix can be accessed using **array subscripting** syntax. Applying a single subscript to a matrix treats the matrix as **an array of column vectors**, and selects a single column, whose type is a vector of the same size as the matrix. The leftmost column is column 0.

## Structure and Array Operations <sup>111/213, GLSLangSpec.4.50.pdf</sup>
  > - The **equality** operators and **assignment** operator are only allowed if the two operands are same size and type. The operands **cannot** contain any opaque types
  > - When using the equality operators, two structures are equal if and only if all the members are **component-wise equal**, and **two arrays are equal** if and only if all the elements are element-wise equal.

## Assignment Operator  <sup>111/213, GLSLangSpec.4.50.pdf</sup>
- Assignments of values to variable names are done with the assignment operator( = )
  > `lvalue-expression = rvalue-expression`
     - The lvalue-expression evaluates to an l-value. 
     - The assignment operator stores the value of rvalueexpression into the l-value .
     - returns that **r-value** with the type and precision of **lvalue-expression**.
     - explicitly type-conversions by constructor.
     - implicitly type-conversions.
     - L-values must be writable.
     - Rules to determine L-Value. <sup>111/213, GLSLangSpec.4.50.pdf</sup>

- `lvalue op= expression` is equivalent to `lvalue = lvalue op expression`.     
- Expressions on the **left** of an assignment are evaluated before expressions on the **right** of the assignment.

## Vector and Matrix Operations  <sup>115/213, GLSLangSpec.4.50.pdf</sup>
- With a few exceptions, operations are component-wise.
  > operating independently on each component of the vector or matrix
- The exceptions are:
  - matrix multiplied by vector
  - vector multiplied by matrix
  - matrix multiplied by matrix. 
- These do not operate component-wise, but perform the correct linear algebraic multiply.
## Specs & Courses
- [GLSLangSpec.4.50 pdf](https://www.khronos.org/registry/OpenGL/specs/gl/GLSLangSpec.4.50.pdf)
- [glspec44.core pdf](https://www.khronos.org/registry/OpenGL/specs/gl/glspec44.core.pdf)
- [How to Use ComputeShader in OpenGL@OSU](https://www.khronos.org/assets/uploads/developers/library/2014-siggraph-bof/KITE-BOF_Aug14.pdf)