# Changelog

## 1.14.3

- Update development dependencies and demo tooling.

## 1.14.2

- Update development dependencies to address security alerts.

## 1.14.1

- Update bundled multilingual number conversion from to-words 7.2.0 to 7.4.1 in the JavaScript, ESM, and browser packages.

## Native 1.14.0, Python 3.0.1, Java 1.14.0

- Rebuild the Korean and English native converters with URL/backtick-code preservation, safe large-number handling, corrected signed currency, decimal unit ranges, and international phone extensions.
- Bundle the rebuilt Linux, Windows, and macOS libraries in Python and Java packages without changing their public APIs or runtime requirements.
- Add binding regressions for protected text, unsafe integers, signed amounts, and native version, plus cross-platform Java verification.
- Preserve UTF-8 Java input on Windows and include the 32-bit Windows compiler runtime without requiring an extra DLL installation.
- Voice-agent session APIs remain JavaScript/browser only. npm 1.14.0 is unchanged.

## 1.14.0

- Add isolated JavaScript voice-agent sessions with streaming buffers, interruption reset, pronunciation overrides, explicit date ordering, and labelled identifier readings.
- Preserve URLs and backtick code across automatic conversion and extraction APIs.
- Read Korean/English decimal unit ranges, international phone numbers, and extensions.

- Preserve unsupported numeric values instead of overflowing or silently rounding large integers.
- Correct localized negative currency amounts and preserve unsupported currency precision.
- Avoid repeated matching inside long numbers and reuse locale formatters.
- Support parentheses inside English and generic-language manual phone tags.

## 1.13.4

- Preserve explicit manual readings and accept expanded results within the original input limit.
- Reject inherited object properties as language codes, respect explicit tag filters, and read negative and ranged English currency amounts in JavaScript and native builds.
- Keep the demo usable after conversion errors, enforce input limits, and expose all 37 TTS language codes.
- Separate package versions and require coverage checks before npm publishing.

## 1.13.3

- Update bundled number-to-word conversion to to-words 7.2.0, including corrected locale-specific wording and spacing.
- Keep the JavaScript, ESM, and browser bundles consistent with the updated conversion rules.

## 1.13.2

- Correct the npm README support table to show Python 3.11 or later for the Python package. JavaScript and browser behavior is unchanged.

# [1.13.0](https://github.com/neosapience/typecast-autotag/compare/v1.12.0...v1.13.0) (2026-07-16)


### Bug Fixes

* address multilingual autotag review findings ([f8e3d48](https://github.com/neosapience/typecast-autotag/commit/f8e3d48446a5dfd4812564a20336f5ab884f3154))


### Features

* improve multilingual AICC autotagging ([03dd5f8](https://github.com/neosapience/typecast-autotag/commit/03dd5f8ea8c335c0372fbe7c278ae78efeb2f783))
* support all SSFM v3.0 languages ([30b0ce3](https://github.com/neosapience/typecast-autotag/commit/30b0ce3ea678fdf3887eb07095fbe271fd84ee46))

# [1.12.0](https://github.com/neosapience/typecast-autotag/compare/v1.11.0...v1.12.0) (2026-07-15)

# [1.11.0](https://github.com/neosapience/typecast-autotag/compare/v1.10.0...v1.11.0) (2026-07-14)

### Features

- add Simplified Chinese auto-tagging for core TTS patterns in the JavaScript/browser SDK, with 31 demo examples and 67 regression tests ([a57cf70](https://github.com/neosapience/typecast-autotag/commit/a57cf70e1c0db8c798de1e2ec3aec0620e7528be))

# [1.10.0](https://github.com/neosapience/typecast-autotag/compare/v1.9.0...v1.10.0) (2026-07-14)

### Features

- add Japanese auto-tagging for core TTS patterns in the JavaScript/browser SDK, with 31 demo examples and 63 regression tests ([4b34566](https://github.com/neosapience/typecast-autotag/commit/4b34566354c70106c23da5e999d7af008926fa5c))

# [1.9.0](https://github.com/neosapience/typecast-autotag/compare/v1.8.1...v1.9.0) (2026-07-14)

### Features

- improve Korean and English auto-tagging for attached number units, contextual scores, valid dates, currencies, explicit ranges, and manual-tag composition ([5cb40ca](https://github.com/neosapience/typecast-autotag/commit/5cb40cad223707e71d796aecc6887811c3c7e55e))

### Security

- enforce the 10,000-character public input limit and remove exponential backtracking from English temperature range detection ([5cb40ca](https://github.com/neosapience/typecast-autotag/commit/5cb40cad223707e71d796aecc6887811c3c7e55e))

## [1.8.1](https://github.com/neosapience/typecast-autotag/compare/v1.8.0...v1.8.1) (2026-06-18)


### Bug Fixes

* improve Korean phone number pauses ([ee6c282](https://github.com/neosapience/typecast-autotag/commit/ee6c282670f809f1085604a1d7909ba5113b26a7))

# [1.8.0](https://github.com/neosapience/typecast-autotag/compare/v1.7.0...v1.8.0) (2026-06-16)


### Features

* Enhance address line patterns by adding support for various bracket types in regex, improving recognition accuracy. Update tests to validate the removal of brackets and unnecessary information from recognized addresses. ([85ccfc2](https://github.com/neosapience/typecast-autotag/commit/85ccfc295bdb90f53ecc45a9e0abe400a791335f))
* Enhance address processing by adding functions to convert road name numbers to Korean and improve bracket content removal. Update auto-tagging logic to preprocess address lines, ensuring better recognition and formatting of addresses. Add tests to validate new functionality and ensure accuracy in address transformations. ([2b7dae0](https://github.com/neosapience/typecast-autotag/commit/2b7dae01b23c7bde5fa6282186226940c215043b))
* Enhance address tagging functionality by adding support for various complete address patterns, including road names and brackets for districts, and implement conversion for N동N format without room numbers. Update tests to cover new patterns and ensure comprehensive coverage of address formats. ([049ef3e](https://github.com/neosapience/typecast-autotag/commit/049ef3eb684a3be24b5b90518bc340c496b54ae8))
* Implement address line processing to remove unnecessary brackets from recognized address patterns, enhancing the accuracy of address tagging. Add tests to verify the removal of brackets while preserving essential information like floor numbers. ([7eaac63](https://github.com/neosapience/typecast-autotag/commit/7eaac639b8dc4f53dfb12c8f3471cc800788ed3b))
* Refine address line patterns to improve recognition accuracy by adding new regex for administrative districts and enhancing existing patterns. Update tests to validate the removal of unnecessary information from recognized addresses. ([b072cb9](https://github.com/neosapience/typecast-autotag/commit/b072cb92e72b8acfa14a7779e0f59458702988ae))

## [Unreleased]

### Features

- English module is now wired into the top-level package API. `autoTag(text, { language: 'en' })`, `manualTag`, `autoTagWithManual`, `extractAutoTags`, `getSupportedAutoTags('en')` and the `english` namespace re-export are all callable from the public entry point. Previously the English module existed under `src/english/` but the top-level dispatcher only knew about Korean, so `{ language: 'en' }` threw `Unsupported language: en` (TASK-12482).

### Bug Fixes (English module — TASK-12506)

- `minsec`: compact `NmNs` durations are no longer eaten by the distance handler when preceded by ambiguous keywords. `approximately 3m20s` now reads as `approximately three minutes twenty seconds` instead of `approximately three meters20s`. The `distanceContext` regex grew a `(?!\d)` lookahead on the trailing `m` so it never crosses into a duration.
- `order`: queue / line contexts and bare ordinals after a colon label now convert. `5th in queue` → `fifth in queue`, `Position: 5th` → `Position: fifth`.
- `number`: large comma-grouped numbers that are followed by an adjacent noun (or separated from their noun by an adjective) now spell themselves out. `5,000 participants` → `five thousand participants`, `10,000 bonus points` → `ten thousand bonus points`. Money keeps winning on `$1,500` because of overlap priority.
- `duration` range: the English `X to Y minutes` / `X to Y seconds` range is now caught and both numbers convert. Previously only `hours` / `days` / `weeks` / `months` / `years` ranges were handled, so `30 to 45 minutes` left the `30` as a digit.

### Known Gaps Still Open (deferred to follow-up)

- `money`: `$X,XXX.00` integer-only output still reads as `one thousand eighty dollars` rather than `one thousand and eighty dollars`. Changing this affects `numberToEnglish` callers more broadly and was kept out of scope.
- `flight`: airline 2-letter codes are still emitted as space-separated letters (`AA301` → `A A three zero one`). Picking one canonical convention (joined / dotted / phonetic / spelled-out name) is a separate decision.

# [1.5.0](https://github.com/neosapience/typecast-autotag/compare/v1.4.0...v1.5.0) (2026-01-02)


### Features

* Initialize demo project for Typecast Autotag with React, including HTML, CSS, TypeScript configuration, and example usage. Set up Vite for development and build processes. ([4c8dd6f](https://github.com/neosapience/typecast-autotag/commit/4c8dd6fecf3dc2e66a616f6a46a61bc55a2c7b34))

# [1.4.0](https://github.com/neosapience/typecast-autotag/compare/v1.3.0...v1.4.0) (2026-01-02)


### Features

* Add English auto-tagging functionality with comprehensive tagging support for various contexts. Implement tagging for dates, times, numbers, and more, along with extensive unit tests to ensure accuracy and reliability. ([cddf520](https://github.com/neosapience/typecast-autotag/commit/cddf520edf8920953a94ab82ff080313ffe79530))
* Add Korean and English documentation for Typecast Autotag library, enhancing README files with comprehensive language support, installation instructions, and usage examples. Introduce new README.KR.md for Korean users and update existing README.md for clarity and consistency. ([60c6278](https://github.com/neosapience/typecast-autotag/commit/60c6278758496e732f34db95afdd082f9a66919b))
* Add version synchronization and post-build scripts for Typecast Autotag library. Introduce sync-version.js to update version across bindings and post-c-build.sh to automate native library copying for Python and Java bindings. Update package.json scripts accordingly and increment C binding version to 1.3.0. ([5aa4f80](https://github.com/neosapience/typecast-autotag/commit/5aa4f80d1daa96d8e120a18ca6e8d0ceb91eba5c))
* Enhance Typecast Autotag library with English support, adding auto-tagging functions for English text processing. Update documentation to reflect new features and improve clarity for both Korean and English usage. ([6cf6248](https://github.com/neosapience/typecast-autotag/commit/6cf6248fb342e8f2ffe9707652d35b551c3e7a03))
* Introduce Java binding for Typecast Autotag library with comprehensive documentation, examples, and native library integration. Enhance testing capabilities and add support for various platforms. ([bdd0076](https://github.com/neosapience/typecast-autotag/commit/bdd0076ed87844245e11e08103b472d84f65930c))

# [1.3.0](https://github.com/neosapience/typecast-autotag/compare/v1.2.0...v1.3.0) (2026-01-02)


### Features

* Add Python binding for Typecast Autotag library with comprehensive documentation and examples. Include support for manual and automatic tagging, context management, and multi-platform native library integration. ([2ff3e06](https://github.com/neosapience/typecast-autotag/commit/2ff3e060d0177c75fa56982c7997640c1208476f))

# 1.2.0 (2026-01-02)


### Bug Fixes

* Correct spacing in auto-tagging output for Korean text to ensure natural speech synthesis. Update tests to reflect changes in expected output for various patterns including phone numbers, dates, and amounts. ([4f718b1](https://github.com/neosapience/typecast-autotag/commit/4f718b10e4eff20c82e1c0ff894f9db804d6dd75))
* Fix Docker build for x86_64 Linux with -fPIC flags for QuickJS ([da4cac4](https://github.com/neosapience/typecast-autotag/commit/da4cac439124077d6d4c658cda9c069ca46fe449))
* Update minsec function to ensure safe parsing of time components by providing default values for undefined matches. This improves robustness against unexpected input formats. ([1b64820](https://github.com/neosapience/typecast-autotag/commit/1b64820652037379e76acd1f7222dfb51bb68dab))


### Features

* Add account tagging functionality and enhance date handling in Korean numeral conversion. Implement new patterns for account numbers and update date conversion logic to improve output consistency. Update tests to reflect changes in expected results for various date formats and account scenarios. ([1c3724e](https://github.com/neosapience/typecast-autotag/commit/1c3724e2c447e3ff330741cd334ff6151b2aca8e))
* Add C binding for TypeCast AutoTag library with Docker build support, including example usage and comprehensive README documentation. Enhance build scripts and include necessary files for integration. ([e8c1630](https://github.com/neosapience/typecast-autotag/commit/e8c16307eead39c8db5f457c42816d9f68e8a709))
* Add comprehensive ARS scenario tests for various services including tech support, insurance, hospital reservations, airline bookings, hotel services, education, government inquiries, real estate, car services, and banking. Implement auto-tagging functionality to ensure accurate numeral conversions and enhance user experience across multiple contexts. ([889cff6](https://github.com/neosapience/typecast-autotag/commit/889cff6b8516920b734e302e8b3136b5c105f344))
* Add duration and floor tagging patterns to enhance Korean numeral conversion. Implement corresponding functions and tests for accurate transformations of time periods and building floors, ensuring comprehensive coverage of various scenarios and edge cases. ([262f2f6](https://github.com/neosapience/typecast-autotag/commit/262f2f68aa073be5927fc4aba8c184cd4060de5b))
* Add macOS support for Typecast Autotag C Library with Universal Binary build. Update Makefile, scripts, and documentation for cross-platform compatibility, including new E2E tests for macOS. ([a91b157](https://github.com/neosapience/typecast-autotag/commit/a91b157edc579f83a1273f857ad1bc77a66da3ce))
* Add native Korean numeral and ordinal conversion functions for numbers 1-99, including support for counting and time representation. Enhance number-to-Korean functionality with new utility methods for accurate Korean numeral expressions. ([3f1f179](https://github.com/neosapience/typecast-autotag/commit/3f1f1794fba79a87f10b13304a2e74e511d349b3))
* Add new auto-tagging patterns for ratio, jari, and number in Korean text. Implement corresponding conversion functions and enhance auto-tagging capabilities. Add comprehensive tests to validate functionality and ensure accurate numeral conversions across various scenarios. ([fd3f10d](https://github.com/neosapience/typecast-autotag/commit/fd3f10db23e198b83bcd7a09063e93afa0c428b2))
* Add new tagging functions for car numbers, flights, seats, and lectures in Korean numeral conversion. Enhance auto-tagging patterns and update tests to ensure accurate transformations and comprehensive coverage of various scenarios. ([94fea54](https://github.com/neosapience/typecast-autotag/commit/94fea54f9dfced998cc3cf1f1cb36d412c548872))
* Add new tagging functions for weight, mile, area, serial, bakil, room number, and jong in Korean numeral conversion. Enhance duration patterns to include days and update tests to reflect the addition of new tags, increasing the total supported tags to 27. ([844e827](https://github.com/neosapience/typecast-autotag/commit/844e8276f04fd1eeb3d232d4261949c3174096a5))
* Add release-it configuration and GitHub token setup to streamline automated releases. Include detailed instructions in README.md for creating releases and managing release assets. ([ccedf58](https://github.com/neosapience/typecast-autotag/commit/ccedf580989a2b196c85b6759c8d0a3d56ce749c))
* Add support for 24-hour time format in Korean numeral conversion. Introduce new utility function for 24-hour hour representation and update time function to handle seconds and new options for formatting. Enhance tests to cover various edge cases and ensure accurate conversions. ([5a972e1](https://github.com/neosapience/typecast-autotag/commit/5a972e123f75064fde4a4879badcd1b2e3903a56))
* Add support for parsing year strings with thousand separators and additional suffixes. Implement a utility function to remove thousand separators and enhance input validation for various formats, including edge cases for NaN and Infinity. Update tests to cover new formats and ensure accurate Korean numeral conversion. ([95ce5b1](https://github.com/neosapience/typecast-autotag/commit/95ce5b1a87a6c82aaac89ea49dea2bcfe543bc63))
* Add support for phonetic code in digits and phone functions, allowing customizable pronunciation for numbers. Update interfaces and tests to reflect new options for separator and phonetic usage, ensuring accurate Korean pronunciation. ([e804ccb](https://github.com/neosapience/typecast-autotag/commit/e804ccb219084f788c3314474a0daef073d86c08))
* Add Windows support for Typecast Autotag C Library with Docker-based build and testing. Introduce new build scripts, Dockerfiles, and update Makefile and documentation for cross-platform compatibility. ([7759fef](https://github.com/neosapience/typecast-autotag/commit/7759fef1f072bcec2c98839382442718a29da7e7))
* Bump version to 1.1.0 and expand Korean auto-tagging capabilities with additional tags for distance, temperature, volume, data capacity, fraction, and inch. Update documentation to reflect 37 supported tags. ([8c3562b](https://github.com/neosapience/typecast-autotag/commit/8c3562b066d3a694a70ef014e72a3df8308c6afe))
* Enhance auto-tagging functionality for Korean text by adding new patterns for counting units and implementing comprehensive test cases for various ARS scenarios. Update existing patterns to include additional counting units and ensure accurate numeral conversions in test cases. ([226a1b4](https://github.com/neosapience/typecast-autotag/commit/226a1b42d2877924d5ea318b45e0056e6a0e4d72))
* Enhance digits function to handle decimal points and non-numeric characters. Update tests to cover edge cases including leading zeros, negative signs, and custom separators. ([dc3c3e3](https://github.com/neosapience/typecast-autotag/commit/dc3c3e324e1c2533ce66a831bc1c5af679a39a74))
* Enhance Korean auto-tagging by adding new abbreviations for OTP and CCTV, and implement terminal pattern recognition for airport terminal numbers. Update related test cases for accurate representation. ([8d4ccf5](https://github.com/neosapience/typecast-autotag/commit/8d4ccf5313ccab17fe97e3fb783b8bbce4233124))
* Enhance Korean auto-tagging by updating serial number transformation to include hyphen conversion and update related test cases for consistency ([eaa490f](https://github.com/neosapience/typecast-autotag/commit/eaa490f2f41f86f66c9c71451942e7c25cb7a0a6))
* Enhance Korean day parsing functionality by adding support for various formats including D-day, N일째/N일차, and thousands separators. Update tests to cover new cases and improve input handling. ([fdb0437](https://github.com/neosapience/typecast-autotag/commit/fdb04378f618a777f1b370cf79c91a2a9725af09))
* Enhance Korean numeral conversion by adding new tagging functions for distance, year-month, and gIbun. Update duration patterns to include new formats and improve money handling for negative values. Adjust tests to reflect these changes, ensuring comprehensive coverage of various scenarios. ([6ced46f](https://github.com/neosapience/typecast-autotag/commit/6ced46f3c9af1f40f896dd37bf70793215fbe738))
* Enhance Korean numeral conversion by adding support for large units (만원, 억원, 조원, 경원) and ratios (배). Implement corresponding functions and tests to validate accurate transformations in various contexts, including edge cases for spacing and formatting. ([7cb87cd](https://github.com/neosapience/typecast-autotag/commit/7cb87cdab6a393d5e09ef98f8d5646a297e807a0))
* Enhance minsec function to support various time formats and options. Add parsing for hours, minutes, and seconds in both English and Korean, along with customizable prefix and suffix. Update tests to cover new functionality and edge cases. ([42553f9](https://github.com/neosapience/typecast-autotag/commit/42553f97a6eda320c5574a19165c984178749580))
* Enhance name function to handle whitespace normalization and mixed character types. Update tests to cover edge cases for Korean, English, numbers, and special characters, ensuring proper separation and formatting. ([5acb7bb](https://github.com/neosapience/typecast-autotag/commit/5acb7bb58c66eca191cf4dcf61cbfd1e537b37d1))
* Enhance phone function to support customizable input delimiters and include/exclude separator words. Update tests to cover various phone number formats, special characters, and edge cases, ensuring accurate pronunciation in Korean. ([d7bc96e](https://github.com/neosapience/typecast-autotag/commit/d7bc96eb4ff3d71720dde2dbb4e6f8ad9294a9f7))
* Enhance piece function to support decimal numbers and improve unit parsing. Add validation for numeric inputs and update tests to cover edge cases, including large numbers and string inputs with units. ([363a7cc](https://github.com/neosapience/typecast-autotag/commit/363a7cc1b235ea294e172925d94e880c34d718d8))
* Enhance point function to support negative and positive number parsing, including edge cases for Infinity and NaN. Update tests to cover various string formats, decimal handling, and special cases for accurate Korean numeral conversion. ([262f3c1](https://github.com/neosapience/typecast-autotag/commit/262f3c1dd82457e9cedf6e0663e5edec80e7efbc))
* Enhance testing framework for Typecast Autotag C Library with E2E tests and update documentation. Add new scripts for Docker-based testing and improve build scripts. Update package dependencies for better compatibility. ([3dee2cc](https://github.com/neosapience/typecast-autotag/commit/3dee2cc83f50d289b274c7e5b55b6e099cdf67ec))
* Expand Korean numeral conversion by adding new tagging functions for weight, mileage, area, serial numbers, stay duration, room numbers, types/kinds, distance, car plates, flight numbers, and seat numbers. Update README to reflect the new tags and enhance tests to ensure comprehensive coverage, increasing the total supported tags to 32. ([1fec538](https://github.com/neosapience/typecast-autotag/commit/1fec5382e72baf9fed696929297650fe51ed3501))
* Extend datetime parsing to support milliseconds and time zones in ISO 8601 format. Update logic to return original input for invalid date or time components. Add comprehensive tests for various datetime formats, including edge cases and custom separators. ([9c09158](https://github.com/neosapience/typecast-autotag/commit/9c09158a9c7e5677b9bd589b3691118747cfc0ac))
* Implement auto-tagging functionality for various Korean text patterns including phone numbers, dates, times, and more. Introduce manual tagging options and enhance parsing logic to minimize false positives. Add comprehensive tests for all new features and edge cases to ensure accurate conversions. ([2daa5c3](https://github.com/neosapience/typecast-autotag/commit/2daa5c3305c75866b359cc3b2feeaec274f572ad))
* Implement irregular month pronunciation rules in Korean date and month functions. Update tests to reflect changes in month representations for June and October, ensuring compliance with standard pronunciation guidelines. ([31147b0](https://github.com/neosapience/typecast-autotag/commit/31147b07eaae5ca51a3af40f5637085af57a005c))
* Implement multi-architecture support for Typecast Autotag C Library. Add Dockerfiles and build scripts for Linux and Windows multi-architecture builds, update Makefile and documentation for new build targets, and enhance E2E testing framework to cover all architectures. ([aa47f41](https://github.com/neosapience/typecast-autotag/commit/aa47f4144659caf858807b677f1eeb0d174a9988))
* Improve money function to handle NaN and Infinity cases, and enhance input validation. Add extensive tests for edge cases, including large numbers and various string formats. ([ee0f887](https://github.com/neosapience/typecast-autotag/commit/ee0f8873e84f52576e6c1f6f9a12709eae89cf3a))
* Initialize Typecast Autotag SDK with ESLint, Prettier, Jest, and TypeScript configuration. Add core functionality for text preprocessing, including tag-based conversion and automatic pattern detection. Include README and setup instructions. ([a12f8fb](https://github.com/neosapience/typecast-autotag/commit/a12f8fb0535a87058b21ef6ae9263f0b1534f4af))
* Introduce core functionality for TypeCast AutoTag library, including auto-tagging and manual-tagging capabilities for Korean text. Implement language module registry, type definitions, and main API functions for recognizing and converting patterns like phone numbers, dates, and amounts. Add comprehensive examples and documentation for usage. ([6fc7c8c](https://github.com/neosapience/typecast-autotag/commit/6fc7c8cc71cee9ab85a84e3dabc083d0db2c18d1))
* Migrate from QuickJS to Duktape for JavaScript execution in C binding, enhancing compatibility and performance. Update build scripts and dependencies, including Babel for ES5 transformation and polyfills for Duktape support. ([e2b1a7c](https://github.com/neosapience/typecast-autotag/commit/e2b1a7c1fec01750ccc6f24b73e2856e627270b6))
* Update Korean auto-tagging to convert lot numbers into individual digits and adjust related test cases for accurate representation ([56ab6b1](https://github.com/neosapience/typecast-autotag/commit/56ab6b1b2ee601420f94c14153fbddfdbeaba4ee))
* Update order function to handle negative numbers, NaN, and Infinity. Enhance parsing for string inputs and add comprehensive tests for various edge cases, including large numbers and suffix options. ([9de9057](https://github.com/neosapience/typecast-autotag/commit/9de9057e47a6bb070b5119b879118173ebb3ce2e))
* Update README and add new tagging functions for account, ratio, jari, number, duration, and floor in Korean numeral conversion. Adjust tests to reflect the addition of new tags, increasing the total supported tags to 20. ([f2380e1](https://github.com/neosapience/typecast-autotag/commit/f2380e1d1bd9e235a331cdf0e49ce79241173c83))
* Update version to 1.0.0 and enhance Korean auto-tagging for decimal seconds and credit patterns ([af368a2](https://github.com/neosapience/typecast-autotag/commit/af368a2947f7cf7a033ae3710e8baba63dc770dd))
