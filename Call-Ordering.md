# Ordering, in one place

Three calls depend on when they run, and the failure when they are wrong does not say so:

1. `copa_setup_test_targets()` **before** any `copa_glob_unit` / `copa_make_unit`.
2. `copa_setup_sanitizers()` **before** `add_subdirectory(test)`, so the units are created with
   the flags.
3. `copa_setup_coverage()` **after** `add_subdirectory(test)`, so the test targets it depends on
   exist.
