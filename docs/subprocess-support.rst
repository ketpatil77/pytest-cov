==================
Subprocess support
==================

Before pytest-cov 7.0, pytest-cov collected coverage from Python subprocesses automatically.
Starting with 7.0, subprocess coverage is opt-in through coverage.py. To keep measuring subprocesses, enable the
subprocess patch in the coverage configuration file used by pytest-cov.

In :file:`.coveragerc`:

.. code-block:: ini

    [run]
    patch = subprocess

In :file:`setup.cfg` or :file:`tox.ini`, use the ``coverage:`` section prefix:

.. code-block:: ini

    [coverage:run]
    patch = subprocess

In :file:`pyproject.toml`:

.. code-block:: toml

    [tool.coverage.run]
    patch = ["subprocess"]

Note that if you enable the subprocess patch then ``parallel = true`` is automatically set.

If it still doesn't produce the same coverage as before you may need to enable more patches, see the `coverage config <https://coverage.readthedocs.io/en/latest/config.html#run-patch>`_ and `subprocess <https://coverage.readthedocs.io/en/latest/subprocess.html>`_ documentation.
