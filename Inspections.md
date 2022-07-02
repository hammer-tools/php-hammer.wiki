These are the currently supported inspections.

# Code Style

## Nullable type format

This inspection allows normalizing the definition of nullable types.

You can decide between using the short (`?int`) or long (`int|null`) format.

<small>Since 0.1.0</small>

## Nullable type on the rightmost side

This inspection reinforces that the nullable type (`null` itself) will always be the rightmost type among the types.

**Example:** in a list of types like `null|string|int`, it will be suggested to use like `string|int|null`.
 
## Array can be packed

This inspection reinforces that some array structures can be packed.

**Example:** `[ 0 => 'a', 1 => 'b' ]` can be replaced with just `[ 'a', 'b' ]`.

## Case separator format

This inspection reinforces the type of separator used after the `switch() case/default` clauses, which can be a colon (eg. `case 123: ...`) or semicolon (eg. `case 123; ...`).

## Sort use() variables

This inspection reinforces that the order of variables in `use()` is the same order that this variables are used internally by the own function.

# Flow Optimization

## Redundant return point

This inspection identifies redundant `return` points that can be safely removed.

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