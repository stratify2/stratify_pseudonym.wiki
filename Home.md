# Project Stratify B

_Stratify_ subjects are associated to two recruitment centres, **LONDON** and **SOUTHAMPTON**, and further divided into **patients** and **controls**.

# PSC1 pseudonym code

Only acquisition centres can convert between identifying recruitment data and PSC1 codes.

## PSC1 code structure

We associate a specific prefix to PSC1 codes of each of the resulting classes:

|             |    LONDON   | SOUTHAMPTON |                         |
| ----------- |-------------|-------------|-------------------------|
| **Patient** |    010001   |   090001    | _600 subjects / centre_ |
| **Control** |    010000   |   090000    | _400 subjects / centre_ |

Please note that LONDON control subjects should be recruited from the Imagen cohort, so we do not need to generate new specific pseudoyms for them. Just re-use existing Imagen pseudonym codes. A limited set of 50 new such codes have nevertheless been generated, just in case some LONDON control subjects are recruited outside the Imagen cohort.

Pseudonyms are generated for all subjects of the above defined classes. These 12-digit codes are a concatenation of:
- a prefix **P** made of 6 digits, as documented in the table above,
- a main code **C** made of 5 digits, unique across all subjects (whether Imagen or Stratify),
- a check digit **D** made of a single digit, and obtained by applying the [Damm algorithm](https://en.wikipedia.org/wiki/Damm_algorithm) to the concatenation of **P and C**, to detect invalid codes.

We make sure the [Damerau–Levenshtein distance](//en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance) between the concatenation of **C and D** for any two subjects is at least 3, in order to mitigate the risk of manual input errors.

[[images/010001567895.png]]

## PSC1 generation

We ran Python script [`stratify_generate_codes.py`](https://github.com/stratify2/stratify_pseudonym/blob/master/stratify_generate_codes.py) as follows:

```shell
stratify_generate_codes.py | sort > stratify_codes_2017-07-20.txt
```

# PSC2 pseudonym code

Only NeuroSpin, acting as a trusted third party, can convert between PSC1 and PSC2 codes.

## PSC2 code structure

We associate a specific prefix to the PSC2 codes of patients and controls:

|             | prefix |                 |
| ----------- |--------|-----------------|
| **Patient** |  0001  | _1200 subjects_ |
| **Control** |  0000  | _450 subjects_  |

This is consistent with Imagen:
* Imagen subjects already use `0000` as a PSC2 prefix.
* Some LONDON Imagen subjects will be used as Stratify controls.

The 12-digit PSC2 pseudonym codes are a concatenation of:
* a prefix P made of 4 digits, as documented in the table above,
* a main code C made of 7 digits, unique across all subjects (whether Imagen, c-VEDA or Stratify),
* a check digit D made of a single digit, and obtained by applying the Damm algorithm to the concatenation of P and C, to detect invalid codes.

We make sure the [Damerau–Levenshtein distance](//en.wikipedia.org/wiki/Damerau%E2%80%93Levenshtein_distance) between the concatenation of **C and D** for any two subjects is at least 3, in order to mitigate the risk of manual input errors.

## PSC2 generation

We ran Python script [`stratify_generate_psc2.py`](https://github.com/stratify2/stratify_pseudonym/blob/master/stratify_generate_pscc2.py) as follows:

```shell
stratify_generate_psc2.py > stratify_psc2_2017-07-28.txt
```

# PSC1–PSC2 conversion table
