# Accuknox India Private Limited — Assessment

Answers to a Django assessment: three questions on how `post_save` signals
behave, plus a custom-class exercise.

Each snippet is a standalone illustration meant to be read, not a runnable
project — there is no Django app, `settings.py` or `models.py` here, and the
snippets import a `MyModel` that is assumed to exist.

---

## The snippets

### [`code snippet.py`](code%20snippet.py) — are signals synchronous?

A `post_save` receiver that prints from inside the handler.

**Yes, by default.** Django sends signals synchronously: `Model.objects.create()`
does not return until every connected receiver has run. Nothing is queued and
nothing runs in the background, so a slow receiver slows down the save that
triggered it.

### [`code snippet 2.py`](code%20snippet%202.py) — do signals run in the same thread?

The caller and the handler each print `threading.get_ident()`.

**Yes.** Both print the same thread id. A signal is an ordinary function call
made by the sender, not a dispatch onto a worker, so the receiver inherits the
caller's thread — and anything thread-local, such as the current request,
is still in scope inside it.

### [`code snippet 3.py`](code%20snippet%203.py) — do signals share the caller's transaction?

The caller opens `transaction.atomic()`, creates the object, then raises to
force a rollback. The handler tries to write a related row.

**Yes.** The receiver runs inside the same atomic block, so the rollback takes
the handler's write with it — work done in a `post_save` receiver is not
durable just because the save succeeded. This is why side effects that must
survive belong in `transaction.on_commit()` rather than in `post_save`.

### [`custom class.py`](custom%20class.py) — iterable / indexable class

**This file is currently empty.** The exercise still needs to be written.

---

## Two things to fix before submitting

- `code snippet 3.py` uses `OtherModel` without importing or defining it, so as
  written it would raise `NameError` rather than demonstrate the rollback. The
  surrounding `try/except` would swallow that and print it as if it were the
  transaction error — which hides the very thing the snippet is meant to show.
- `code snippet.py` and `code snippet 3.py` both have a line break inside an
  import (`from` and `.models` split across lines), which is a syntax error.
  It looks like a copy-paste artefact.
