# Django Coding & Testing Standards

## 1. Formatting & Linting
- **Auto-formatting**: All files must be formatted using `black`.
- **EditorConfig**: Respect the project's `.editorconfig`. Python files use 4 spaces; HTML files use 2 spaces.
- **PEP 8**: Follow PEP 8 unless otherwise specified. Use `flake8` for linting.
- **Line Length**:
    - Code: Up to **88 characters** (aligned with `black`).
    - Documentation, comments, and docstrings: Wrap at **79 characters**.

## 2. String Formatting
- **Methods**: `%`, `f-strings`, or `.format()` are allowed based on readability.
- **f-strings Guidelines**:
    - Use only for plain variable/property access (e.g., `f"hello {user.name}"`).
    - For complex logic or function calls, assign to a local variable first.
    - **Prohibited**: Do not use f-strings for translatable strings (logging, errors).
- **Refactoring**: Do not perform unrelated refactoring of existing code just to change formatting methods.

## 3. Naming & Documentation
- **Variables/Functions**: Use `snake_case` (e.g., `get_unique_voters()`).
- **Classes**: Use `InitialCaps` (PascalCase).
- **Comments**: Avoid "we" (e.g., use "Loop over" instead of "We loop over").
- **Docstrings**: Follow PEP 257 and match existing project style.

## 4. Testing Standards
- **Assertions**:
    - Use `assertRaisesMessage()` and `assertWarnsMessage()` to check specific messages.
    - Use `assertIs(..., True/False)` for booleans instead of `assertTrue`/`assertFalse` to verify exact types.
- **Test Docstrings**: 
    - State expected behavior directly.
    - Omit "Tests that" or "Ensures that".
    - Append ticket references at the end: `(#12345)`.

## 5. Modern Python Features
- **PEP 448**: Use unpacking generalizations for merging mappings (`{**x, **y}`) or sequences (`[*a, *b]`).
