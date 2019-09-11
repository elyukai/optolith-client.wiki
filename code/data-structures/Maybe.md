**WIP**

`type Maybe a = Just a | Nothing`

The `Maybe` type encapsulates an optional value. In JavaScript, you usually use `null` and/or `undefined`, but `Maybe` makes it way easier to use an optional value in a functional programming context. `Maybe` is a union type of `Just` and `Nothing`, where `Just` contains a value and `Nothing` is empty.

Do not use `null` or `undefined`. Instead, use `Maybe`. If there is a value returned by a JavaScript function that possibly returns `undefined` or `null`, you can convert it to a `Maybe` by using the `Maybe` constructor.

## Example

In the following example, we try to get the AP of the currently open hero and default to 0 if there is no open hero.

```ts
const getTotalAPFromCurrentHero: (heroes: OrderedMap<string, Record<Hero>>) =>
                                 (state: Record<AppState>) => number =
  heroes =>
    pipe (
      // no hero could be currently open, so it returns Maybe<string>
      getCurrentHeroIdFromState,

      // Looks up the id in the heroes map if an id is available. It could not
      // be in the map, so it returns a Maybe again
      bindF (lookupF (heroes)),

      // Gets the AP total from the hero
      fmap (HA.adventurePointsTotal),

      // default to 0 if no hero was found, otherwise return the AP
      fromMaybe (0)
    )
```

**Note:** This is not a real-world example, as we usually don't access the state this way, but it's better to briefly explain how `Maybe` works.

## Table of Contents

### Constructors

Function | Short description
:-- | :--
[`Maybe`](#Maybe) | Creates a new `Maybe` from the given nullable value.
[`Just`](#Just) | Creates a new `Just` from the passed value.
[`Nothing`](#Nothing) | The empty `Maybe`.

### `Maybe`-specific functions

Function | Short description
:-- | :--
[`fromJust`](#fromJust) | The `fromJust` function extracts the element out of a `Just` and throws an error if its argument is `Nothing`.
[`fromMaybe`](#fromMaybe) | The `fromMaybe` function takes a default value and and `Maybe` value. If the `Maybe` is `Nothing`, it returns the default values otherwise, it returns the value contained in the `Maybe`.
[`fromMaybe_`](#fromMaybe_) | Lazy version of `fromMaybe`.
[`maybe`](#maybe) | The `maybe` function takes a default value, a function, and a `Maybe` value. If the `Maybe` value is `Nothing`, the function returns the default value. Otherwise, it applies the function to the value inside the `Just` and returns the result.
[`maybe_`](#maybe_) | Lazy version of `maybe`.
[`maybeRNull`](#maybeRNull) |
[`maybeRNullF`](#maybeRNullF) |
[`listToMaybe`](#listToMaybe) | The `listToMaybe` function returns `Nothing` on an empty list or `Just (a)` where `a` is the first element of the list.
[`maybeToList`](#maybeToList) | The `maybeToList` function returns an empty list when given `Nothing` or a singleton list when not given `Nothing`.
[`catMaybes`](#catMaybes) | The `catMaybes` function takes a list of `Maybe`s and returns a list of all the `Just` values.
[`mapMaybe`](#mapMaybe) | The `mapMaybe` function is a version of `map` which can throw out elements. If particular, the functional argument returns something of type `Maybe b`. If this is `Nothing`, no element is added on to the result list. If it is `Just b`, then `b` is included in the result list.
[`imapMaybe`](#imapMaybe) | The `imapMaybe` function is a version of `imap` which can throw out elements. If particular, the functional argument returns something of type `Maybe b`. If this is `Nothing`, no element is added on to the result list. If it is `Just b`, then `b` is included in the result list.
[`normalize`](#normalize) | Creates a new `Maybe` from the given nullable value. If the value is already an instance of `Maybe`, it will just return the value.
[`ensure`](#ensure) | Creates a new `Just a` from the given value if the given predicate evaluates to `True` and the given value is not nullable. Otherwise returns `Nothing`.
[`maybeToNullable`](#maybeToNullable) | The `maybeToNullable` function returns `null` when given `Nothing` or returns the value inside the `Just`.
[`maybeToUndefined`](#maybeToUndefined) | The `maybeToUndefined` function returns `undefined` when given `Nothing` or returns the value inside the `Just`.
[`joinMaybeList`](#joinMaybeList) | Returns an empty list on `Nothing`, otherwise the contained list.
[`isMaybe`](#isMaybe) | The `isMaybe` function returns `True` if its argument is a `Maybe`.

### Applicative

Function | Short description
:-- | :--
[`pure`](#pure) | Lift a value.
[`ap`](#ap) | Sequential application.

### Alternative

Function | Short description
:-- | :--
[`alt`](#alt) | Returns the first `Maybe` if it is `Just`, otherwise the second.
[`alt_`](#alt_) | Lazy version of `alt`.
[`altF`](#altF) | Flipped version of `alt`.
[`altF_`](#altF_) | Lazy version of `alt_`.
[`empty`](#empty) |
[`guard`](#guard) |
[`guard_`](#guard_) | Lazy version of `guard`.
[`guardReplace`](#guardReplace) | `guardReplace (cond) (x)` returns `Just (x)` if `cond` is `True`, otherwise `Nothing`.

### Monad

Function | Short description
:-- | :--
[`bind`](#bind) |
[`bindF`](#bindF) |
[`then`](#then) | Sequentially compose two actions, discarding any value produced by the first, like sequencing operators (such as the semicolon) in imperative languages.
[`thenF`](#thenF) | Flipped version of `then`.
[`kleisli`](#kleisli) | Left-to-right Kleisli composition of monads.
[`join`](#join) | The `join` function is the conventional monad join operator. It is used to remove one level of monadic structure, projecting its bound argument into the outer level.
[`mapM`](#mapM) | `mapM f xs` takes a function and a list and maps the function over every element in the list. If the function returns a `Nothing`, it is immediately returned by the function. If `f` did not return any `Nothing`, the list of unwrapped return values is returned as a `Just`. If `xs` is empty, `Just []` is returned.
[`liftM2`](#liftM2) | Promote a function to a monad, scanning the monadic arguments from left to right.
[`liftM3`](#liftM3) | Promote a function to a monad, scanning the monadic arguments from left to right.
[`liftM3`](#liftM3) | Promote a function to a monad, scanning the monadic arguments from left to right.
[`liftM4`](#liftM4) | Promote a function to a monad, scanning the monadic arguments from left to right.
[`liftM5`](#liftM5) | Promote a function to a monad, scanning the monadic arguments from left to right.

### Foldable

Function | Short description
:-- | :--
[`foldr`](#foldr) | Right-associative fold of a structure.
[`foldl`](#foldl) | Left-associative fold of a structure.
[`toList`](#toList) | List of elements of a structure, from left to right.
[`fnull`](#fnull) | Test whether the structure is empty. The default implementation is optimized for structures that are similar to cons-lists, because there is no general way to do better.
[`flength`](#flength) | Returns the size/length of a finite structure as an `Int`. The default implementation is optimized for structures that are similar to cons-lists, because there is no general way to do better.
[`elem`](#elem) | Does the element occur in the structure?
[`elemF`](#elemF) | Flipped version of `elem`.
[`sum`](#sum) | The `sum` function computes the sum of the numbers of a structure.
[`product`](#product) | The `product` function computes the product of the numbers of a structure.
[`concat`](#concat) | The concatenation of all the elements of a container of lists.
[`concatMap`](#concatMap) | Map a function over all the elements of a container and concatenate the resulting lists.
[`and`](#and) | `and` returns the conjunction of a container of Bools. For the result to be `True`, the container must be finite `False`, however, results from a `False` value finitely far from the left end.
[`or`](#or) | `or` returns the disjunction of a container of Bools. For the result to be `False`, the container must be finite `True`, however, results from a `True` value finitely far from the left end.
[`orN`](#orN) |
[`any`](#any) | Determines whether any element of the structure satisfies the predicate.
[`all`](#all) | Determines whether all elements of the structure satisfy the predicate.
[`notElem`](#notElem) | `notElem` is the negation of `elem`.
[`find`](#find) | The `find` function takes a predicate and a structure and returns the leftmost element of the structure matching the predicate, or `Nothing` if there is no such element.

### Ord

Function | Short description
:-- | :--
[`gt`](#gt) | Returns if the *second* value is greater than the first value.
[`lt`](#lt) | Returns if the *second* value is lower than the first value.
[`gte`](#gte) | Returns if the *second* value is greater than or equals the first value.
[`lte`](#lte) | Returns if the *second* value is lower than or equals the first value.

### Semigroup

Function | Short description
:-- | :--
[`mappend`](#mappend) | Concatenates the `Semigroup`s contained in the two `Maybe`s, if both are of type `Just a`. If at least one of them is `Nothing`, it returns the first element.

## Constructors

#### <a name="Maybe" href="#Maybe">`Maybe :: (a | undefined | null) -> Maybe a`</a>

Creates a new `Maybe` from the given nullable value.

Use only if you get a value returned by a JavaScript function that possibly returns `undefined` or `null`. To lift a value into a `Maybe` context, use `Just`!

#### <a name="Just" href="#Just">`Just :: a -> Maybe a`</a>

Creates a new `Just` from the passed value.

#### <a name="Nothing" href="#Nothing">`Nothing :: Maybe a`</a>

The empty `Maybe`.

There is only one instance of `Nothing` available in the app, which means, you can use reference equality testing.

```ts
Nothing === Nothing // true
```

You should use `isNothing`, though, as `===` is not a type guard for `Nothing`, which means, `Nothing` is still not excluded in subsequent code.

## `Maybe`-specific functions

#### <a name="fromJust" href="#fromJust">`fromJust :: Maybe a -> a`</a>

The `fromJust` function extracts the element out of a `Just` and throws an error if its argument is `Nothing`.

This should not be used in a production context, as it can throw an error. Only use with care.

#### <a name="fromMaybe" href="#fromMaybe">`fromMaybe :: a -> Maybe a -> a`</a>

The `fromMaybe` function takes a default value and and `Maybe` value. If the `Maybe` is `Nothing`, it returns the default values otherwise, it returns the value contained in the `Maybe`.

This is typically used to remove the `Maybe` context from a value. As it could be `Nothing`, you need to provide a default value.

#### <a name="fromMaybe_" href="#fromMaybe_">`fromMaybe_ :: (() -> a) -> Maybe a -> a`</a>

The `fromMaybe_` function takes a default value and and `Maybe` value. If the `Maybe` is `Nothing`, it returns the default values otherwise, it returns the value contained in the `Maybe`.

Lazy version of `fromMaybe`.

If the computation of the default value for `fromMaybe` is non-trivial, use `fromMaybe_`, otherwise `fromMaybe`.

#### <a name="maybe" href="#maybe">`maybe :: b -> (a -> b) -> Maybe a -> b`</a>

The `maybe` function takes a default value, a function, and a `Maybe` value. If the `Maybe` value is `Nothing`, the function returns the default value. Otherwise, it applies the function to the value inside the `Just` and returns the result.

#### <a name="maybe_" href="#maybe_">`maybe_ :: (() -> b) -> (a -> b) -> Maybe a -> b`</a>

The `maybe_` function takes a default value, a function, and a `Maybe` value. If the `Maybe` value is `Nothing`, the function returns the default value. Otherwise, it applies the function to the value inside the `Just` and returns the result.

Lazy version of `maybe`.

#### <a name="maybeRNull" href="#maybeRNull">`maybeRNull :: (a -> b) -> Maybe a -> b`</a>

#### <a name="maybeRNullF" href="#maybeRNullF">`maybeRNullF :: Maybe a -> (a -> b) -> b`</a>

#### <a name="listToMaybe" href="#listToMaybe">`listToMaybe :: [a] -> Maybe a`</a>

The `listToMaybe` function returns `Nothing` on an empty list or `Just (a)` where `a` is the first element of the list.

#### <a name="maybeToList" href="#maybeToList">`maybeToList :: Maybe a -> [a]`</a>

The `maybeToList` function returns an empty list when given `Nothing` or a singleton list when not given `Nothing`.

#### <a name="catMaybes" href="#catMaybes">`catMaybes :: [Maybe a] -> [a]`</a>

The `catMaybes` function takes a list of `Maybe`s and returns a list of all the `Just` values.

#### <a name="mapMaybe" href="#mapMaybe">`mapMaybe :: (a -> Maybe b) -> [a] -> [b]`</a>

The `mapMaybe` function is a version of `map` which can throw out elements. If particular, the functional argument returns something of type `Maybe b`. If this is `Nothing`, no element is added on to the result list. If it is `Just b`, then `b` is included in the result list.

#### <a name="imapMaybe" href="#imapMaybe">`imapMaybe :: (Int -> a -> Maybe b) -> [a] -> [b]`</a>

The `imapMaybe` function is a version of `imap` which can throw out elements. If particular, the functional argument returns something of type `Maybe b`. If this is `Nothing`, no element is added on to the result list. If it is `Just b`, then `b` is included in the result list.

#### <a name="normalize" href="#normalize">`normalize :: (a | Maybe a) -> Maybe a`</a>

Creates a new `Maybe` from the given nullable value. If the value is already an instance of `Maybe`, it will just return the value.

#### <a name="ensure" href="#ensure">`ensure :: (a -> Bool) -> a -> Maybe a`</a>

Creates a new `Just a` from the given value if the given predicate evaluates to `True` and the given value is not nullable. Otherwise returns `Nothing`.

#### <a name="maybeToNullable" href="#maybeToNullable">`maybeToNullable :: Maybe a -> (a | null)`</a>

The `maybeToNullable` function returns `null` when given `Nothing` or returns the value inside the `Just`.

#### <a name="maybeToUndefined" href="#maybeToUndefined">`maybeToUndefined :: Maybe a -> (a | undefined)`</a>

The `maybeToUndefined` function returns `undefined` when given `Nothing` or returns the value inside the `Just`.

#### <a name="joinMaybeList" href="#joinMaybeList">`joinMaybeList :: Maybe [a] -> [a]`</a>

Returns an empty list on `Nothing`, otherwise the contained list.

#### <a name="isMaybe" href="#isMaybe">`isMaybe :: a -> Bool`</a>

The `isMaybe` function returns `True` if its argument is a `Maybe`.

## Applicative

#### <a name="pure" href="#pure">`pure :: a -> Maybe a`</a>

Lift a value.

#### <a name="ap" href="#ap">`ap :: Maybe (a -> b) -> Maybe a -> Maybe b`</a>

Sequential application.

## Alternative

#### <a name="alt" href="#alt">`alt :: Maybe a -> Maybe a -> Maybe a`</a>

Returns the first `Maybe` if it is `Just`, otherwise the second.

#### <a name="alt_" href="#alt_">`alt_ :: Maybe a -> Maybe a -> Maybe a`</a>

Returns the first `Maybe` if it is `Just`, otherwise the second.

Lazy version of `alt`.

#### <a name="altF" href="#altF">`altF :: Maybe a -> Maybe a -> Maybe a`</a>

Returns the second `Maybe` if it is `Just`, otherwise the first.

Flipped version of `alt`.

#### <a name="altF_" href="#altF_">`altF_ :: Maybe a -> Maybe a -> Maybe a`</a>

Returns the second `Maybe` if it is `Just`, otherwise the first.

Flipped version of `alt_`.

#### <a name="empty" href="#empty">`empty :: Maybe a`</a>

#### <a name="guard" href="#guard">`guard :: Bool -> Maybe ()`</a>

```ts
guard (true)  = pure (true)
guard (false) = empty
```

#### <a name="guard_" href="#guard_">`guard_ :: (() -> Bool) -> Maybe ()`</a>

```ts
guard_ (() => true)  = pure (true)
guard_ (() => false) = empty
```

Lazy version of `guard`.

#### <a name="guardReplace" href="#guardReplace">`guardReplace :: Bool -> a -> Maybe a`</a>

`guardReplace (cond) (x)` returns `Just (x)` if `cond` is `True`, otherwise `Nothing`.

## Monad

#### <a name="bind" href="#bind">`bind :: Maybe a -> (a -> Maybe b) -> Maybe b`</a>

#### <a name="bindF" href="#bindF">`bindF :: Monad m => (a -> m b) -> m a -> m b`</a>

#### <a name="then" href="#then">`then :: Maybe a -> Maybe b -> Maybe b`</a>

Sequentially compose two actions, discarding any value produced by the first, like sequencing operators (such as the semicolon) in imperative languages.

```a >> b = a >>= \ _ -> b```

#### <a name="thenF" href="#thenF">`thenF :: Maybe a -> Maybe b -> Maybe a`</a>

Sequentially compose two actions, discarding any value produced by the second.

Flipped version of `then`.

#### <a name="kleisli" href="#kleisli">`kleisli :: (a -> Maybe b) -> (b -> Maybe c) -> a -> Maybe c`</a>

Left-to-right Kleisli composition of monads.

#### <a name="join" href="#join">`join :: Maybe (Maybe a) -> Maybe a`</a>

The `join` function is the conventional monad join operator. It is used to remove one level of monadic structure, projecting its bound argument into the outer level.

#### <a name="mapM" href="#mapM">`mapM :: (a -> Maybe b) -> [a] -> Maybe [b]`</a>

`mapM f xs` takes a function and a list and maps the function over every element in the list. If the function returns a `Nothing`, it is immediately returned by the function. If `f` did not return any `Nothing`, the list of unwrapped return values is returned as a `Just`. If `xs` is empty, `Just []` is returned.

#### <a name="liftM2" href="#liftM2">`liftM2 :: (a1 -> a2 -> r) -> Maybe a1 -> Maybe a2 -> Maybe r`</a>

Promote a function to a monad, scanning the monadic arguments from left to right.

#### <a name="liftM3" href="#liftM3">`liftM3 :: (a1 -> a2 -> a3 -> r) -> Maybe a1 -> Maybe a2 -> Maybe a3 -> Maybe r`</a>

Promote a function to a monad, scanning the monadic arguments from left to right.

#### <a name="liftM4" href="#liftM4">`liftM4 :: Maybe m => (a1 -> a2 -> a3 -> a4 -> r) -> m a1 -> m a2 -> m a3 -> m a4 -> m r`</a>

Promote a function to a monad, scanning the monadic arguments from left to right.

#### <a name="liftM5" href="#liftM5">`liftM5 :: Maybe m => (a1 -> a2 -> a3 -> a4 -> a5 -> r) -> m a1 -> m a2 -> m a3 -> m a4 -> m a5 -> m r`</a>

Promote a function to a monad, scanning the monadic arguments from left to right.

## Foldable

#### <a name="foldr" href="#foldr">`foldr :: (a -> b -> b) -> b -> Maybe a -> b`</a>

Right-associative fold of a structure.

#### <a name="foldl" href="#foldl">`foldl :: (b -> a -> b) -> b -> Maybe a -> b`</a>

Left-associative fold of a structure.

#### <a name="toList" href="#toList">`toList :: Maybe a -> [a]`</a>

List of elements of a structure, from left to right.

#### <a name="fnull" href="#fnull">`fnull :: Maybe a -> Bool`</a>

Test whether the structure is empty. The default implementation is optimized for structures that are similar to cons-lists, because there is no general way to do better.

#### <a name="flength" href="#flength">`flength :: Maybe a -> Int`</a>

Returns the size/length of a finite structure as an `Int`. The default implementation is optimized for structures that are similar to cons-lists, because there is no general way to do better.

#### <a name="elem" href="#elem">`elem :: Eq a => a -> Maybe a -> Bool`</a>

Does the element occur in the structure?

Always returns `False` if the provided `Maybe` is `Nothing`.

#### <a name="elemF" href="#elemF">`elemF :: Eq a => Maybe a -> a -> Bool`</a>

Does the element occur in the structure?

Always returns `False` if the provided `Maybe` is `Nothing`.

Flipped version of `elem`.

#### <a name="sum" href="#sum">`sum :: Num a => Maybe a -> a`</a>

The `sum` function computes the sum of the numbers of a structure.

#### <a name="product" href="#product">`product :: Num a => Maybe a -> a`</a>

The `product` function computes the product of the numbers of a structure.

### Specialized folds

#### <a name="concat" href="#concat">`concat :: Maybe [a] -> [a]`</a>

The concatenation of all the elements of a container of lists.

#### <a name="concatMap" href="#concatMap">`concatMap :: (a -> [b]) -> Maybe a -> [b]`</a>

Map a function over all the elements of a container and concatenate the resulting lists.

#### <a name="and" href="#and">`and :: Maybe Bool -> Bool`</a>

`and` returns the conjunction of a container of Bools. For the result to be `True`, the container must be finite `False`, however, results from a `False` value finitely far from the left end.

```haskell
and Nothing = true
and Just x  = x
```

#### <a name="or" href="#or">`or :: Maybe Bool -> Bool`</a>

`or` returns the disjunction of a container of Bools. For the result to be `False`, the container must be finite `True`, however, results from a `True` value finitely far from the left end.

```haskell
or Nothing = false
or Just x  = x
```

#### <a name="orN" href="#orN">`orN :: Bool | Undefined -> Bool`</a>

```haskell
orN True == True
orN False == False
orN Undefined == False
```

#### <a name="any" href="#any">`any :: (a -> Bool) -> Maybe a -> Bool`</a>

Determines whether any element of the structure satisfies the predicate.

```haskell
any _ Nothing  = False
any f (Just x) = f x
```

#### <a name="all" href="#all">`all :: (a -> Bool) -> Maybe a -> Bool`</a>

Determines whether all elements of the structure satisfy the predicate.

```haskell
any _ Nothing  = True
any f (Just x) = f x
```

### Searches

#### <a name="notElem" href="#notElem">`notElem :: Eq a => a -> Maybe a -> Bool`</a>

`notElem` is the negation of `elem`.

#### <a name="find" href="#find">`find :: (a -> Bool) -> Maybe a -> Maybe a`</a>

The `find` function takes a predicate and a structure and returns the leftmost element of the structure matching the predicate, or `Nothing` if there is no such element.

## Ord

#### <a name="gt" href="#gt">`gt :: Maybe a -> Maybe a -> Bool`</a>

Returns if the *second* value is greater than the first value.

If one of the values is `Nothing`, `(>)` always returns `false`.

#### <a name="lt" href="#lt">`lt :: Maybe a -> Maybe a -> Bool`</a>

Returns if the *second* value is lower than the first value.

If one of the values is `Nothing`, `(<)` always returns `false`.

#### <a name="gte" href="#gte">`gte :: Maybe a -> Maybe a -> Bool`</a>

Returns if the *second* value is greater than or equals the first value.

If one of the values is `Nothing`, `(>=)` always returns `false`.

#### <a name="lte" href="#lte">`lte :: Maybe a -> Maybe a -> Bool`</a>

Returns if the *second* value is lower than or equals the first value.

If one of the values is `Nothing`, `(<=)` always returns `false`.

## Semigroup

#### <a name="mappend" href="#mappend">`mappend :: Semigroup a => Maybe a -> Maybe a -> Maybe a`</a>

Concatenates the `Semigroup`s contained in the two `Maybe`s, if both are of type `Just a`. If at least one of them is `Nothing`, it returns the first element.
