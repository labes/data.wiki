List of possible additional features for the data types and more abstract ideas. Some of them may be too general to have a meaningful name and use.

## Pair

* Constructor which duplicates the reference to both the pair's left and right  
    `Pair.of(value) = Pair.of(value, value)`
* Applications of the distributive law with the sum type  
    `T * (L + R) -> (T * L) + (T * R)`  
    `(L + R) * T -> (L * T) + (R * T)`  
  and factorization  
    `(T * L) + (T * R) -> T * (L + R)`  
    `(L * T) + (R * T) -> (L + R) * T`
* Parallel `equals` and `hashCode` alternatives.

## Either

* Bifunctorial map.
* Left and right fold  
    `(L -> R) -> R`  
    `(R -> L) -> L`  
  which evaluate the given function only if the result is not already present on the other side.
* Application of the right value to a given consumer.
* Application of the value to a left or a right consumer.

## Maybe

* Constructor that filters out null references.
* Constructors taking the left or the right value of an Either.
* Dual method of `hasValue`.
* Filtering method (like `filter`).
* Application of the contained value to a given consumer (like `forEach`).
