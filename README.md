Phase 4: Packaging & Publication

1. Fill in `pyproject.toml` metadata: name, version, description, readme, license, `requires-python`, dependencies, classifiers, and project URLs.

2. Build the package
   ```bash
   pip install --upgrade build twine
   python -m build
   ```
   This creates a wheel and an sdist in `dist/`.

3. Validate the build
   ```bash
   twine check dist/
   ```
   This catches README rendering and metadata problems before upload.

4. Release to TestPyPI first
   ```bash
   twine upload --repository testpypi dist/
   ```
   Then test the install in a fresh virtual environment:
   ```bash
   pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ yourpackage
   ```
   The extra index lets dependencies resolve from real PyPI.

5. Release to PyPI
   ```bash
   twine upload dist/
   ```
