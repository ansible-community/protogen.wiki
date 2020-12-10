# Running tests locally

## Using tox to orchestrate testing

We picked [tox](https://pypi.org/project/tox/) because it is very easy to use and allows developer to run exactly the kind of tests he wants at some point. 

If you want to list available environments just run `tox -v` but if you alway want to see their description, run `tox -va`, which should give you an output similar with the one below:

```
$ tox -va
default environments:
coverage  -> Auto-generated environment to run: ansible-test coverage
default   -> Auto-generated environment to run: molecule test -s default
lint_all  -> Auto-generated environment to run: molecule lint on all scenarios
linters   -> [no description]
sanity    -> Auto-generated environment to run: ansible-test sanity
units     -> Auto-generated environment to run: ansible-test units

additional environments:
lint      -> Runs all linting tasks
packaging -> Builds the collection
molecule  -> Runs `molecule test -s default` directly
make      -> Runs make from inside venv.
```

All auto-generated environments related to ansible testing are added dynamically by tox-ansible plugin. To activate this plugin you only need to add the snipped below to your existing tox.ini file:

```ini
# tox.ini
[tox]
requires =
    tox-ansible >= 1.0.0a0
```

What happens is that this plugin exposes each molecule scenario as a tox environment and each ansible-test command as well.

Instead of running `ansible-test sanity` after building installing and changing the current directory to the one required by ansible-test, you just run `tox -e sanity` which hides the ugly bits for you, including installing ansible if needed inside a virtual environment.


## Molecule scenarios

If your molecule scenarios are not stored at the root of your repository the plugin will prepend the path to them in order to avoid collisions between various scenarios with the same name from different folders.
