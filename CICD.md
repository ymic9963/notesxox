# CICD
Continuous Integration / Continuous Development

This is done through the git provider's CICD implementation.

## GitHub Actions
Examples of workflows that I've written,

```
name: YAML lint, format, validate

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - name: Install yamllint
        run: |
          pip install yamllint
      - name: Lint YAML files
        run: |
          yamllint Mage-KiCad-Custom-Rules.yaml
  autoformat:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: docker://ghcr.io/google/yamlfmt:latest
        with:
          args: Mage-KiCad-Custom-Rules.yaml
  json-yaml-validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - name: json-yaml-validate
        uses: GrantBirki/json-yaml-validate@v4.0.0
        with:
          files: Mage-KiCad-Custom-Rules.yaml
          json_schema: schema.json
          yaml_as_json: true
```

```
name: Generate 'all' target

permissions:
  contents: write

on:
  push:
    branches:
      - main

jobs:
  generate-all:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install deps
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run script
        run: |
          python gen_dru.py -r all -o generated

      - name: Set short SHA
        run: echo "SHORT_SHA=${GITHUB_SHA::7}" >> $GITHUB_ENV

      - name: Create release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: gen-${{env.SHORT_SHA}}
          name: Latest generation (${{github.run_number}})
          body: Generating the 'all' target from the latest commit (${{github.sha}})
          files: generated/**
        env:
          GITHUB_TOKEN: ${{secrets.GITHUB_TOKEN}}

```

```
name: "Sphinx: Render docs"

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r docs/requirements.txt
          pip install kicost --no-deps
          pip install -r docs/requirements-kicost.txt

      - name: Set PYTHONPATH for src/ layout
        run: echo "PYTHONPATH=$GITHUB_WORKSPACE/src" >> $GITHUB_ENV

      - name: Build HTML docs
        run: sphinx-build -M html docs/ docs/_build/

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: html-docs
          path: docs/_build/html/

      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        if: github.ref == 'refs/heads/main'
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: docs/_build/html
```
