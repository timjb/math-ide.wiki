# Notation

* Handling of `...`
  * Prior art: Coq
    ```coq
    Notation "∀  x .. y , P" := (forall x, .. (forall y, P) ..)
      (at level 200, x binder, y binder, right associativity) :
      category_theory_scope.
    ```