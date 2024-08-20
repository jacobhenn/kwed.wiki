# identity elimination

to prove something involving identities, you may use the eliminator for the identity type. this (the based version) is of type
```
(
    A: Type,
    x: A,
    P: (y: A, p: = A x y) → Type,
    refl_case: P x (refl x),
    y: A,
    p: = A x y,
) → P y p
```