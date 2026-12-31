This is a `Django Commons <https://github.com/django-commons>`_ project. By contributing you agree to abide by the `Contributor Code of Conduct <https://github.com/django-commons/membership/blob/main/CODE_OF_CONDUCT.md>`_.

Building the documentation
--------------------------

From the repository root, run these commands in a virtual environment.
Sphinx imports the package to generate the API reference.

.. code-block:: console

   $ python -m pip install -r docs/requirements.txt -e .
   $ python -m sphinx -W --keep-going -b html docs docs/_build/html
