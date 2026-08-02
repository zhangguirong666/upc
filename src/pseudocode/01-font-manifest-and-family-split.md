# 01 Font Manifest And Family Split

```text
ALGORITHM 1A: BUILD FONT MANIFEST

INPUT:
    FONT_DIRECTORY
    SOURCE_LICENSE_REGISTRY

OUTPUT:
    FONT_MANIFEST

FOR each font file:
    READ file name, relative path, file hash, family name, subfamily name,
         PostScript name, version, vendor identifier, supported Unicode values,
         supported scripts, embedded license description, and license URL.
    MATCH the file with the source/license registry.
    STORE source organization, source URL, acquisition date, license name,
          license URL, redistribution status, and notes.
REMOVE exact duplicates using file hash.
RETURN FONT_MANIFEST.

ALGORITHM 1B: FAMILY-LEVEL SPLIT

INPUT:
    FONT_MANIFEST
    TRAIN_RATIO
    VALIDATION_RATIO
    TEST_RATIO
    SPLIT_SEED

NORMALIZE family names.
GROUP all styles from the same family into one indivisible family group.
OPTIONALLY stratify groups by supported script and valid sample count.
SHUFFLE family groups using SPLIT_SEED.
ASSIGN entire family groups to training, validation, or test.
ASSERT:
    no family appears in more than one split;
    no identical file hash appears in more than one split;
    no duplicate PostScript name crosses splits.
EXPORT one row per font file with split metadata.
```
