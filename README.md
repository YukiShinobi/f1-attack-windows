# Attack window tracker

On which consecutive laps was a car inside a chosen gap at the detection point?

Use one following car and one detection point per lap. The enabled flag and strict gap threshold are scenario inputs. A missing lap, a disabled zone or a gap at or above the limit ends a run. This measures opportunities under your assumptions and does not decide official eligibility.

## Try it

Use Python 3.10 or later. All calculations run locally with the standard library.

```sh
python attack_windows.py
python attack_windows.py example.csv
python -m unittest -v
```

Copy [example.csv](example.csv) to try another scenario. Pass its path as the first argument.
The parser accepts UTF-8 CSV, ignores extra named columns and rejects duplicate headers,
missing measurements and non-finite numbers. Input errors go to stderr with exit code 2.

## Input

| Column | Accepted values |
| --- | --- |
| `lap` | integer starting at 1 |
| `gap_s` | zero or more |
| `limit_s` | positive number |
| `enabled` | 0 or 1 |

## Example result

```json
{
  "windows": [
    {
      "start": 4,
      "end": 5
    },
    {
      "start": 8,
      "end": 8
    }
  ],
  "opportunities": 3,
  "longest": 2
}
```

The example uses synthetic data. This independent F1 engineering exercise makes no claim about an actual team or race.
