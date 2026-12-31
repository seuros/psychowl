# Changelog

## 0.2.0 (2026-12-31)

Eight new languages, 26 in total. Wave 3: Bengali, Gujarati, Kannada, Marathi,
Nepali, Tamil and Telugu. Wave 4 starts with Romanian.

- Precompiled gems now hold a binary for both Ruby 4.0 and 4.1, except on
  FreeBSD, where the gem is still 4.0 only.

- Bengali script text is now detected as Bengali instead of having a script
  but no language.
- Hindi, Marathi and Nepali are all written in Devanagari, so Devanagari
  text is now scored between them instead of always being detected as Hindi
  at full confidence. Short Hindi text can come back with a lower confidence.
- Devanagari alphabets: `ळ` favours Marathi, nukta forms favour Hindi.
- Nepali maps to PostgreSQL's `nepali` text search configuration.
- Tamil is the only language written in the Tamil script, so Tamil text is
  detected at full confidence. It maps to PostgreSQL's `tamil` text search
  configuration.
- Gujarati, Kannada and Telugu text is now detected as those languages instead
  of having a script but no language.
- Romanian is scored among the Latin-script languages and maps to PostgreSQL's
  `romanian` text search configuration.

## 0.1.0 (2026-10-08)

First release, for Ruby 4.0+ (CRuby, JRuby 10.1+, TruffleRuby 40+): 18 languages
and 25 scripts. Wave 1: Arabic, English, French, German, Italian, Japanese,
Mandarin, Portuguese, Russian, Spanish. Wave 2: Dutch, Hindi, Indonesian,
Korean, Polish, Turkish, Ukrainian, Vietnamese.

- Pure Ruby engine plus the `psychowl` Rust crate, loaded as an optional
  native extension; a parity suite keeps both bit-identical.
- Precompiled gems for Linux (x86_64/aarch64, glibc and musl), macOS
  (arm64/x86_64) and FreeBSD 15.1 (amd64); a pure Ruby gem for everything
  else.
- `detect`, `detect_lang`, `detect_script`, `candidates`, `segments`,
  `detect_many`, `scripts`; allowlists and denylists that also apply to
  single-language scripts and Han.
- `Lang` with ISO 639-3/639-1 codes, `#locale` and `#pg_regconfig`.
- ActiveModel `language:` validator, `psychowl` CLI.
- Language tables as plain text, a whatlang importer and a trigram profile
  trainer.
