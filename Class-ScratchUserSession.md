Most features of the scratch website require authentication. The scratchapi module provides a user session class, `ScratchUserSession`.

---

Usage:
```python
scratch = scratchapi.ScratchUserSession(:username, :password, remember_password)
```

`:username` - Your scratch username. Must be a string.

`:password` - Your scratch password. Must be a string.

`remember_password` - Whether the class should store your password. Once you are logged in, scratch allows you to manage your account without sending your password in every request, by using a temporary session ID that grants permission to your account. Must be boolean. Defaults to False.

---

Example:
```python
import scratchapi
scratch = scratchapi.ScratchUserSession('Username', 'MyPassword')
```

---
All subcommands of ScratchUserSession can be viewed at [Class ScratchUserSession | Subcommands](https://github.com/Dylan5797/scratchapi/wiki/Class-ScratchUserSession--%7C-Subcommands)