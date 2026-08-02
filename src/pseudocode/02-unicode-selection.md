# 02 Unicode Selection

```text
ALGORITHM 2: SELECTED UNICODE LIST

INPUT:
    SELECTED_UNICODE_TABLE

FOR each row:
    PARSE the hexadecimal Unicode value or sequence.
    VERIFY validity and uniqueness.
    RECORD Unicode value, character display form, Unicode name, script,
           general category, selection group, inclusion reason, and shaping context.

FOR context-sensitive scripts, distinguish:
    nominal character
    variation-selector sequence
    isolated form
    initial form
    medial form
    final form
    mandatory ligature
    optional ligature

SORT by script and Unicode value.
RETURN validated Unicode records.
```
