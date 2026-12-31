# eval-splitter

Splits an LLM evaluation dataset into train, validation, and test files while keeping category proportions.

The same seed always gives the same split, and repeated text across splits is reported as leakage.

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/eval-splitter.git
cd eval-splitter
python -m pip install .
```

## Example

```bash
eval-splitter examples/eval.jsonl --out-dir splits --ratios 50,25,25
```

```text
# eval-splitter report

## Counts

- train: 3
- validation: 0
- test: 3

## Leakage

- none
```

## Details

- `--strata-field` picks the field used to balance the splits.
- `--ratios` sets train, validation, and test percentages.
- `--seed` changes the split, and `--fail-on-leakage` makes leakage an error.
- Very small categories cannot be divided evenly. The six-row example leaves validation empty for that reason.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
