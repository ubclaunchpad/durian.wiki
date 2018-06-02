The following is coding style decisions we have made:

* Use `enum struct` for all `enum`s.
* Use `struct` to bundle things without functions/methods (with the possible exception of a constructor/destructor), use `class` for everything else (i.e. with methods).
* Use `m_` prefix for member/instance variable names and `p_` prefix for pointer names.
* Prefer C++-style casts (e.g. `static_cast`, `dynamic_cast`) over C-style casts.
* Use `nullptr` instead of `NULL`.