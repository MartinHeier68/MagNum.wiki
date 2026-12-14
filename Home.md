# Welcome to the MagNum (`EE#M`) Wiki

**MagNum** (*Magnitude Number*) is a human-readable, lexicographically sortable number representation designed for text-based fields, database keys, log files, and cross-platform data exchange.

---

## Why MagNum?

Standard numeric strings and scientific notation fail when sorted alphabetically (lexicographically) as plain text:

* Plain decimal strings sort `"1000"` before `"20"` because `'1' < '2'`.
* Standard scientific notation (`1.0E3` vs. `2.0E1`) still sorts by the mantissa first, placing `1.0E3` (1,000) before `2.0E1` (20).
* Zero-padded fixed-width numbers (`000000000020`) waste storage space, are hard for humans to read at a glance, and break once an arbitrary maximum length is exceeded.
* Large numbers without thousands separators—and especially zero-padded strings (`000001250000`)—make it hard for humans to gauge scale. 
* Suffix notation keeps numbers compact by using units such as K and M, but it makes it harder for people to compare values and understand their actual size. For example, at first glance, it is not immediately clear that 12K is larger than 500.

**MagNum solves this** by placing a fixed-width magnitude prefix before the separator `#`, followed by the normalized mantissa (`EE#M`). Standard ASCII/EBCDIC `ORDER BY` or `SORT` operations automatically produce the exact mathematical order.
**MagNum's leading magnitude** (`EE#`) gives immediate visual orientation without counting digits.
---

## Format Specification (`EE#M`)

A MagNum string consists of three parts:

| Component | Description |
| :--- | :--- |
| **`EE`** | **Magnitude / Exponent prefix** (fixed-width, zero-padded integer representing the order of magnitude) |
| **`#`** | **Delimiter** separating magnitude from precision digits for instant visual readability |
| **`M`** | **Normalized Mantissa** (significant digits without a decimal point) |

### Examples & Sort Order

When sorted purely as strings (`VARCHAR` / `CHAR`), MagNum values preserve true numerical order:

| Decimal Value | MagNum (`EE#M`) | Lexicographical Rank | Notes |
| ---: | :--- | :---: | :--- |
| `1` | `00#1` | 1 | Single-digit magnitude |
| `20` | `01#2` | 2 | `01#2` sorts after `00#1` |
| `42.5` | `01#4` | 3 | Arbitrary precision in `M` |
| `1,000` | `03#1` | 4 | Sorts after `01#4` |
| `1,250,000` | `06#1` | 5 | Readable at a glance (`6` digits) |

*(Note: Adjust the exponent offset/examples above if your specification uses zero-based exponents like `00#1` for $10^0$ or signed offsets for negative numbers.)*

---

## Key Advantages

* **Database & Mainframe Friendly:** Works natively in `CHAR` and `VARCHAR` columns (e.g., IBM Db2, PostgreSQL, SQLite) without custom collations or casting overhead.
* **ASCII & EBCDIC Compatible:** Uses standard invariant characters (`0–9` and `#`), ensuring identical sort behavior across Linux/Windows (ASCII) and z/OS (EBCDIC).
* **Human-Readable:** Unlike binary encodings or Base64 sortable keys, any engineer can read the magnitude and value directly from a dump or log file.
* **Battle-Tested:** Proven over 13+ years in production environments before its open-source release.

---

## Reference Implementations

The repository includes ready-to-use conversion and validation routines for multiple platforms:

* **SQL (Db2 / Standard SQL):** Scalar functions and expressions for sorting and formatting
* **REXX:** Native z/OS mainframe integration
* **Python:** Reference library and test suite
* **Java:** JVM implementation for enterprise applications

Check the [main repository](https://github.com/martinheier68/MagNum) for source code, test cases, and usage examples.

---

## Typical Use Cases

1. **High-Density System Monitoring:** In terminal-based monitoring views with limited screen width (such as 80- or 132-column consoles), MagNum packs more metrics onto a single data line while keeping every value instantly scannable, sortable, and filterable by magnitude.
2. **Composite Sort Keys:** Embedding numeric counters or sizes inside composite `VARCHAR` keys alongside timestamps or identifiers.
3. **Log & Audit Trails:** Compact, readable metrics that can be filtered and sorted with standard command-line tools (`sort`, `grep`, `awk`).
