Most features of the scratch website require authentication. The ScratchAPI provides a user session class, `ScratchUserSession`. To log in, call the class with your scratch account's username and password.

```python
import scratchapi
scratch = scratchapi.ScratchUserSession('Username', 'MyPassword')
```

After logging in, features of the scratch can be accessed within the session object returned by `ScratchUserSession`