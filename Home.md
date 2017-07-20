# Stratify pseudonyms

_Stratify_ subjects are associated to two recruitment centres, **LONDON** and **SOUTHAMPTON**, and further divided into **patients** and **controls**. We associate a specific prefix to each of the resulting classes:

|             |    LONDON   | SOUTHAMPTON |                         |
| ----------- |-------------|-------------|-------------------------|
| **Patient** |    010001   |   090001    | _600 subjects / centre_ |
| **Control** |    010000   |   090000    | _400 subjects / centre_ |

Please note that LONDON control subjects should be recruited from the Imagen cohort, so we do not need to generate new specific pseudoyms for them. Just re-use existing Imagen pseudonym codes. A limited set of 50 new such codes have nevertheless been generated, just in case some LONDON control subjects are recruited outside the Imagen cohort.

## Pseudonym structure

Pseudonyms are generated for all subjects of the above defined classes. These 12-digit codes are a concatenation of:
- a prefix **P** made of 6 digits, as documented in the table above,
- a main code **C** made of 5 digits, unique across all subjects (whether Imagen or Stratify),
- a check digit **D** made of a single digit, and obtained by applying the [Damm algorithm](https://en.wikipedia.org/wiki/Damm_algorithm) to the concatenation of **P and C**, to detect invalid codes.

We make sure the [Damerau–Levenshtein distance](//en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance) between the concatenation of **C and D** for any two subjects is at least 3, in order to mitigate the risk of manual input errors.

[[images/010001567895.png]]

## Pseudonym generation

We ran Python script [`stratify_generate_codes.py`](https://github.com/stratify2/stratify_pseudonym/blob/master/stratify_generate_codes.py) as follows:

```shell
stratify_generate_codes.py | sort > stratify_codes_2017-07-20.txt
```
