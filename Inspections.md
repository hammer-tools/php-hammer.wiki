Currently, **48 inspections** have been implemented.

# Code Style

<a id="anonymous-function-static-inspection"></a>

## Anonymous function can be static

This inspection checks whether an anonymous function can be `` static ``.

Static functions consume less resources, but it is considered a micro-optimization.
So the focus here is just for code style.

<a id="array-packable-inspection"></a>

## Array can be packed

This inspection reinforces that some array structures can be packed.

**Example:** `` [ 0 => 'a', 1 => 'b' ] `` can be replaced with just `` [ 'a', 'b' ] ``.

<a id="to-string-simplification-inspection"></a>

## Call to __toString() can be simplified

This inspection suggests replace `` __toString() `` with a simple type cast `` (string) ``.

<a id="case-separator-format-inspection"></a>

## Case separator format

This inspection reinforces the type of separator used after the `` switch() `` `` case ``/`` default `` clauses,
which can be a colon (eg. `` case 123: ... ``) or semicolon (eg. `` case 123; ... ``).

<a id="classname-literal-inspection"></a>

## Class name as string can be replaced

This inspection identifies class names being specified as a string,
and then suggests replacing them with the equivalent as `` ::class ``.

<a id="class-self-reference-format-inspection"></a>

## Class self-reference format normalization

This inspection normalizes the class self-reference format
(eg. `` ClassName::class `` becomes `` self::class ``, or vice-versa).

<a id="comparison-scalar-order-inspection"></a>

## Comparison order with scalar normalization

This inspection helps normalize the order of comparisons with scalar types such as strings,
numbers and constants in general.

You can decide whether you prefer scalar types to always be on the left or right side.
In programming, keeping scalar types on the left side is known as **Yoda style**.

<a id="null-check-format-inspection"></a>

## Null check format

This inspection helps normalize the format of the null check.
You may decide to use the `` is_null() `` function or the `` === `` comparison.

Even though `` is_null() `` is a function, PHP has enough optimization that the cost is exactly the same as a comparison.
So just pay attention to the code style. There are no gains or losses here beyond that.

<a id="nullable-type-format-inspection"></a>

## Nullable type format

This inspection allows normalizing the definition of nullable types.

You can decide between using the short (`` ?int ``) or long (`` int|null ``) format.

<a id="nullable-type-rightmost-inspection"></a>

## Nullable type on the rightmost side

This inspection reinforces that the nullable type (`` null `` itself) will always be the rightmost type among the types.

**Example:** in a list of types like `` null|string|int ``, it will be suggested to use like `` string|int|null ``.

<a id="parameter-defaults-null-inspection"></a>

## Parameter defaults to null

This inspection enforces that function parameters that set a default value never set a value other than `` null ``.
The default value must be defined by the function routine itself, whenever the argument is `` null ``.

In this way the user will not need to rewrite the function's default value when he needs to modify the next parameter.
In addition, in an eventual modification of the function, it will not need to be updated by the user.

**Example:**

```php
function clue($items, $between = ", ", $last = " and ") {
    return /** ... */;
}

// Note that it is necessary to rewrite the function's 2nd default argument.
echo clue([ "a", "b", "c" ], ", ", " or ");
```

**Becomes:**

```php
function clue($items, $between = null, $last = null) {
    $between ??= ", ";
    $last    ??= " and ";

    return /** ... */;
}

// Now just use `null` and the function will decide the correct value.
echo clue([ "a", "b", "c" ], null, " or ")
```

<a id="parameter-implicitly-nullable-inspection"></a>

## Parameter is implicitly nullable

This inspection enforces that a typed parameter with
default value `` null `` explicitly define the `` null `` as type.

<a id="backtick-replacement-inspection"></a>

## Replace backtick operator

This inspection suggests replacing the backtick operator (`` `example` ``)
with its equivalent function (`` shell_exec() ``).

This helps to avoid a little visual clutter when reading the code, making the expected behavior very clear.

<a id="cast-intval-inspection"></a>

## Replace function cast to type cast

This inspection checks the use of **function cast** (eg. `` intval() ``, `` strval() `` etc.)
and suggests replacing it with **type cast** (eg. `` (int) ``, `` (string) `` etc.).

Furthermore, this modification is considered a good micro-optimization.

<a id="compact-replacement-inspection"></a>

## Replace with compact()

This inspection checks for an opportunity to replace
an array (whose keys represent variables of the same name) to `` compact() ``.

<a id="sort-use-variables-inspection"></a>

## Sort use() variables

This inspection reinforces that the order of variables in `` use() `` is
the same order that this variables are used internally by the own function.

<a id="string-simplification-inspection"></a>

## String can be simplified

This inspection identifies strings that can be simplified by the type cast `` (string) ``.

<a id="type-cast-normalization-inspection"></a>

## Type cast normalization

This inspection helps normalize the format of type casts `` int ``, `` float `` and `` bool ``.
You can choose to use short or long format.

In addition, it takes the opportunity to update older type casts such as `` double `` and `` real `` to `` float ``.

<a id="unary-operator-format-inspection"></a>

## Unary increase/decrease format

This inspection helps normalize the format of increment and decrement
unary expressions (`` $a++ `` and `` $a-- ``, respectively),
allowing to decide which side the operator should be present.

However, not every unary expression can be modified,
so this inspection only acts in safe conditions.

<a id="string-curly-inspection"></a>

## Variable must have curly braces

This inspection enforces the use of curly braces on variables within strings to clarify the intent of the code.

# Code Smell

<a id="senseless-array-unpacking-inspection"></a>

## Array unpacking can be simplified

This inspection identifies unpacking arrays that are unnecessary,
suggesting replacing them with the array itself.

<a id="compact-duplicated-terms-inspection"></a>

## Duplicated terms in compact()

This inspection identifies duplicated terms in the `` compact() `` function.

<a id="function-error-silenced-inspection"></a>

## Function call using error control operator

This inspection checks the use of the **error control operator**,
also known as **at-operator** (`` @ ``) which allows you to suppress
errors that may occur during the execution of the function.

However, its use is not recommended, since important errors can be suppressed and
modify the expected behavior of the application.

Only at specific points this operator must be used, such as to avoid a race condition using functions like `` mkdir() ``.

<a id="framework-optional-replacement-inspection"></a>

## Replace optional() function

This inspection identifies the use of the `` optional() `` function,
implemented by frameworks like Laravel, and suggests replacing it with the PHP 8.0+ null safe operator,
if available.

**Example:**

```php
return optional($user->profile)->twitter_id;
```

**Becomes:**

```php
return $user->profile?->twitter_id;
```

<a id="conditionals-null-safe-operator-inspection"></a>

## Replace with null-safe operator

This inspection finds the use of the `` && `` operator which can be simplified
into the use of the null-safe operator, available since PHP 8.
A `` (bool) `` cast can be applied under certain conditions to maintain the expected behavior.

**Example:**

```php
return $date && $date->isTomorrow();
```

**Becomes:**

```php
return $date?->isTomorrow();
```

<a id="senseless-array-merge-usage-inspection"></a>

## Senseless array_merge() usage

This inspection checks for senseless `` array_merge() `` usage.

In short, you should use `` array_merge() `` only when there is a set of arrays greater than one.

<a id="senseless-parent-call-empty-inspection"></a>

## Senseless call to empty parent method

This inspection identifies calls to methods belonging to the parent that are empty.

Empty methods are usually created so that an implementation of the class determines that an abstract method
serves no purpose at that level, and that they may be implemented at lower levels.

```php
abstract class A {
    abstract function example();
}

class B extends A {
    function example() { /* literally nothing */ }
}

class C extends B {
    function example() {
        parent::example(); // why?
        /* doSomething() */
    }
}
```

<a id="senseless-number-format-zero-decimal-inspection"></a>

## Senseless number_format() with zero decimal point

This inspection checks calls to the `` number_format() `` function using zero as the decimal argument,
which means that the function used is unnecessary and can be replaced by type casting, with a performance gain of 50%+.

<a id="function-alias-usage-inspection"></a>

## Usage of alias function

This inspection helps to avoid using alias functions by suggesting replacing them with the target function.

# Code Error

<a id="file-classname-case-inspection"></a>

## Class name must match the file that stores it

This inspection verifies that the case of the name of the class that defines the file is
the same as the name of the file. This difference can cause problems when publishing the project to a Unix environment.

<a id="compact-argument-invalid-inspection"></a>

## Invalid compact() argument

This inspection identifies invalid arguments for the `` compact() `` function,
which accepts only <em>strings</em>, <em>arrays of strings</em> or variables representing these types.

<a id="static-anonymous-function-cannot-access-this-inspection"></a>

## Static anonymous function can't access $this

This inspection checks whether a static anonymous function refers to `` $this ``,
which is a **fatal error**.

<a id="compact-inside-short-function-inspection"></a>

## Usage of compact() inside short functions

Using the `` compact() `` function can cause a bug in PHP
(<a href="https://bugs.php.net/bug.php?id=78970">#78970</a>)
where the expected variable cannot be imported automatically.

In this case, the suggestion is to avoid using this function inside short functions
until this problem is resolved.

<a id="native-member-usage-inspection"></a>

## Using native types as objects

This inspection identifies the mistaken use of a variable related to a native type as if it were an object,
generating a fatal error.

# Code Warning

<a id="debug-function-usage-inspection"></a>

## Debug function usage

This inspection notifies the use of debug functions, assisting in locating and removing to the production step.

<a id="missing-parent-call-inspection"></a>

## Missing parent::call()

This inspection ensures that an overridden method is calling its referent parent method.
This guarantees that the class will maintain the behavior declared by the parent method.

<a id="backslash-filename-usage-inspection"></a>

## Usage of backslash on filesystem-related names

This inspection identifies the use of backslash (eg. `` dir\file.php ``) in File System related functions,
also taking into account the `` include `` and `` require `` expressions.

Only Windows allows the use of backslash. When running the file on a Unix server, for example,
you are likely to run into serious problems.

<a id="compact-variable-inspection"></a>

## Variable usage in compact()

This inspection identifies the use of literal variables as argument to the `` compact() `` function.
This is usually an error, as this function should only take strings.

# Deprecation

<a id="dollar-sign-outside-curly-braces-inspection"></a>

## Dollar sign outside of the curly braces

This inspection checks the usage of the dollar sign (`` $ ``) outside of the curly braces on strings,
which is deprecated as of PHP 8.2.

**Important:** using dollar sign **inside** curly braces is still allowed (eg. `` "{$x}" ``),
what is no longer allowed is using **outside** (eg. `` "${x}" ``).

The difference in usage is subtle, so this inspection can help you avoid this type of problem.

# Flow Optimization

<a id="if-simplification-else-inspection"></a>

## Drop useless conditional

This inspection identifies conditionals that can be safely removed,
since their `` else `` structure is identical to the main structure.

<a id="array-map-first-class-inspection"></a>

## First-class callable replacement for array_map()

This inspection checks calls to `` array_map() `` that can be converted to **first-class callables**.

<small>Available as of PHP 8.1.</small>

<a id="if-simplification-and-inspection"></a>

## Merge simple nested conditionals

This inspection identifies nested `` if() `` conditions that can be merged into one.
However, complex conditions are ignored in order to maintain a better visual quality of the code.

**Example:**

```php
if (condition()) {
    if (anotherCondition()) {
        return true;
    }
}
```

**Becomes:**

```php
if (condition() &&
    anotherCondition()) {
    return true;
}
```

<a id="if-simplification-or-inspection"></a>

## Merge simple subsequent conditionals

This inspection identifies `` if() `` conditions that can be merged with subsequent one.
However, complex conditions are ignored in order to maintain a better visual quality of the code.

**Example:**

```php
if (condition()) {
    return true;
}

if (anotherCondition()) {
    return true;
}
```

**Becomes:**

```php
if (condition() ||
    anotherCondition()) {
    return true;
}
```

<a id="redundant-return-point-inspection"></a>

## Redundant return point

This inspection identifies redundant `` return `` points that can be safely removed.

**Example:**

```php
if ($conditional) {
    doSomething();

    // Note: this return point is unnecessary, since that
    // after this if() statement the same return will happen.
    return true;
}

return true;
```

<a id="return-ternary-replacement-inspection"></a>

## Return-ternary can be replaced by if()

This inspection aims to avoid the use of return-ternary, suggesting the replacement with an `` if() ``.
Thus both reading and maintenance becomes simpler.

**Example:**

```php
return expr() ? 123 : 456;
```

**Becomes:**

```php
if (expr()) {
    return 123;
}

return 456;
```

<a id="ternary-simplification-inspection"></a>

## Simplify ternary operation

This inspection analyzes the possibility of simplifying ternary operators with identical or non-identical comparisons.

For example, the code `` $x === $y ? $y : $x `` can be simplified to just `` $x ``,
since if the comparison is `` true ``, it means that the true side is the value of what is being compared (`` $y ``).
And since the false side returns the expression itself as well,
then the ternary operator is unnecessary since the answer will always be the expression itself compared.

**Example:**

```php
return $x === 123 ? 123 : $x;

// If $x is 123, then return 123 (the value of $x itself);
// If $x is not 123, then return the value of $x itself;
// Therefore, the value of $x itself is always returned.
```

# Dead Code

<a id="unused-use-variable-reference-inspection"></a>

## Unused use() reference for variable

This inspection identifies the reference usage for variables in `` use() `` clause
that are never used in write mode. Therefore, the reference can be safely removed.

**Example:**

```php
$example = function () use (&$a, $b) {
    return $a + $b;
}
```

**Becomes:**

```php
$example = function () use ($a, $b) {
    return $a + $b;
}
```

<a id="unused-use-variable-inspection"></a>

## Unused use() variable

This inspection identifies variables declared in `` use() `` clause of anonymous functions
that are not being used and can be safely removed.

