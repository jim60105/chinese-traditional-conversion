# Maintaining the conversion tables

Run `scripts/build_tables.py` from the skill root only for table maintenance. Review the resulting changes before distributing new data. Keep the attribution in `NOTICE.md` and the license files in sync with upstream releases.

## Character mappings

`assets/char_map.json` contains deterministic character substitutions derived from the Unicode Character Database (Unihan) and Taiwan variant rules, including `着` → `著`, `裏` → `裡` and `爲` → `為`. `assets/ambiguous_chars.json` records candidate forms and decisions. The converter consults entries marked `ambiguous` or `todo` for contextual review.

Run `scripts/build_tables.py` to refresh both files from `https://www.unicode.org/Public/UCD/latest/ucd/Unihan.zip`. To use a local archive, pass `--unihan-zip PATH`. The builder preserves curated `safe` and `ambiguous` decisions for existing ambiguous entries and recalculates automatic choices using Big5 character frequency. Check the recorded Unicode version and inspect any changed decisions.

Use `--list-todo` for undecided entries or `--list-auto` to inspect machine choices. Add `--basic-cjk` to limit either list to the basic CJK block. For ambiguous characters, use `keep` for words whose context already settles the original reading. The report still counts these matches.

## General vocabulary

Maintain `assets/term_map.json` by hand. Put unambiguous substitutions in `safe`. For terms that depend on context, provide candidates and a decision rule in `review`. The converter matches multi-character terms after normalizing character forms. Check whether a proposed key also matches a common Taiwan usage after normalization.

Run `scripts/build_tables.py --lint-terms` after edits. It checks for overlapping categories, replacements that could trigger other rules and possible collisions with Taiwanese terms. The NAER vocabulary provides evidence of collisions but cannot identify every valid use.

## Academic terminology

`scripts/build_tables.py --naer` rebuilds `assets/naer_terms.json` from 國家教育研究院 cross-strait terminology datasets. The builder reuses the dataset list in `_meta.datasets` when available. Add `--naer-rescan` to rediscover datasets on `https://data.gov.tw/`. Discovery checks for license code `1` (政府資料開放授權條款第 1 版) and uses up to four concurrent requests. The source files come from `https://opendata.naer.edu.tw/`.

The builder excludes a mainland form if it is also a Taiwan rendering elsewhere in the source corpus. For example, `訪問` can mean a visit or access to a resource. Keep specialist terms advisory so a subject-specific translation cannot silently replace ordinary usage.

By default, a failed CSV download or decoding error aborts the rebuild before it overwrites the existing table. `--naer-allow-partial` permits an incomplete result and sets `_meta.partial` to `true` when files failed. Check this flag, the dataset list and changes in coverage before publication.

Downloads use a revalidating disk cache under `$XDG_CACHE_HOME/chinese-traditional-conversion` or `~/.cache/chinese-traditional-conversion` by default. The fetcher backs off between retries and does not retry permanent errors such as HTTP 404. Reuse the cache to limit upstream traffic.
