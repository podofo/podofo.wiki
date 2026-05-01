# Sharing PoDoFo objects between threads

There are currently no concrete plans to safely share PoDoFo objects between threads. See the short discussion in [#300](https://github.com/podofo/podofo/issues/300) for more details.

# Global settings

We probably want to document that some functions (e.g., `SetMaxLoggingSeverity`, `SetMaxRecursionDepth`, `SetMaxObjectCount`, `SetLogMessageCallback`) need to be called before starting to run things in parallel.

`PdfFontManager::GetFontConfigWrapper()`/`SetFontConfigWrapper()` have a lazy-init race on a `shared_ptr` and should be invoked before going parallel.

# Not threadsafe

`PdfDate` uses `localtime`, which [is not threadsafe on all platforms](https://en.cppreference.com/w/c/chrono/localtime.html).

# FontConfig access

Is there clear documentation about the need for synchronising access to `FontConfig`? I believe 0.9.x had a mutex there that no longer exists?

