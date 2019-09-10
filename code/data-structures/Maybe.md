**WIP**

The `Maybe` type encapsulates an optional value. In JavaScript, you usually use `null` and/or `undefined`, but `Maybe` makes it way easier to use an optional value in a functional programming context. `Maybe` is a union type of `Just` and `Nothing`, where `Just` contains a value and `Nothing` is empty.

Do not use `null` or `undefined`. Instead, use `Maybe`. If there is a value returned by a JavaScript function that possibly returns `undefined` or `null`, you can convert it to a `Maybe` by using the `Maybe` constructor.

## Constructors

### `Maybe :: (a | undefined | null) -> Maybe a`

Creates a new `Maybe` from the given nullable value.

#### Uses

Use only if you get a value returned by a JavaScript function that possibly returns `undefined` or `null`. To lift a value into a `Maybe` context, use `Just`!

### `Just :: a -> Maybe a`

Creates a new `Just` from the passed value.

### `Nothing :: Maybe a`

The empty `Maybe`.

#### Uses

There is only one instance of `Nothing` available in the app, which means, you can use reference equality testing.

```ts
Nothing === Nothing // true
```

You should use `isNothing`, though, as `===` is not a type guard for `Nothing`, which means, `Nothing` is still not excluded in subsequent code.

## `Maybe`-specific functions

### `fromJust :: Maybe a -> a`

The `fromJust` function extracts the element out of a `Just` and throws an error if its argument is `Nothing`.

#### Uses

This should not be used in a production context, as it can throw an error. Only use with care.

### `fromMaybe :: a -> Maybe a -> a`

The `fromMaybe` function takes a default value and and `Maybe` value. If the `Maybe` is `Nothing`, it returns the default values otherwise, it returns the value contained in the `Maybe`.

#### Uses

This is typically used to remove the `Maybe` context from a value. As it could be `Nothing`, you need to provide a default value.

### `fromMaybe_ :: (() -> a) -> Maybe a -> a`

The `fromMaybe_` function takes a default value and and `Maybe` value. If the `Maybe` is `Nothing`, it returns the default values otherwise, it returns the value contained in the `Maybe`.

Lazy version of `fromMaybe`.

#### Uses

If the computation of the default value for `fromMaybe` is non-trivial, use `fromMaybe_`, otherwise `fromMaybe`.

### `maybe :: b -> (a -> b) -> Maybe a -> b`

The `maybe` function takes a default value, a function, and a `Maybe` value. If the `Maybe` value is `Nothing`, the function returns the default value. Otherwise, it applies the function to the value inside the `Just` and returns the result.

### `maybe_ :: (() -> b) -> (a -> b) -> Maybe a -> b`

The `maybe_` function takes a default value, a function, and a `Maybe` value. If the `Maybe` value is `Nothing`, the function returns the default value. Otherwise, it applies the function to the value inside the `Just` and returns the result.

This is a lazy variant of `maybe`.

### `listToMaybe :: [a] -> Maybe a`

The `listToMaybe` function returns `Nothing` on an empty list or `Just a` where `a` is the first element of the list.

### `maybeToList :: Maybe a -> [a]`

The `maybeToList` function returns an empty list when given `Nothing` or a singleton list when not given `Nothing`.

### `catMaybes :: [Maybe a] -> [a]`

The `catMaybes` function takes a list of `Maybe`s and returns a list of all the `Just` values.

### `mapMaybe :: (a -> Maybe b) -> [a] -> [b]`

The `mapMaybe` function is a version of `map` which can throw out elements. If particular, the functional argument returns something of type `Maybe b`. If this is `Nothing`, no element is added on to the result list. If it is `Just b`, then `b` is included in the result list.

### `imapMaybe :: (Int -> a -> Maybe b) -> [a] -> [b]`

The `imapMaybe` function is a version of `imap` which can throw out elements. If particular, the functional argument returns something of type `Maybe b`. If this is `Nothing`, no element is added on to the result list. If it is `Just b`, then `b` is included in the result list.

### `normalize :: (a | Maybe a) -> Maybe a`

Creates a new `Maybe` from the given nullable value. If the value is already an instance of `Maybe`, it will just return the value.

### `ensure :: (a -> Bool) -> a -> Maybe a`

 Creates a new `Just a` from the given value if the given predicate evaluates to `True` and the given value is not nullable. Otherwise returns `Nothing`.

### `maybeToNullable :: Maybe a -> (a | null)`

The `maybeToNullable` function returns `null` when given `Nothing` or returns the value inside the `Just`.

### `maybeToUndefined :: Maybe a -> (a | undefined)`

The `maybeToUndefined` function returns `undefined` when given `Nothing` or returns the value inside the `Just`.

### `isMaybe :: a -> Bool`

The `isMaybe` function returns `True` if its argument is a `Maybe`.
