# News

## 3.2.1 - 2026-12-23

### Improvements

  * `StringScanner#initialize`: Hardened against re-initialization on
    CRuby and JRuby. The position and the match result are reset when
    it's called for an already initialized scanner.
    * GH-243
    * Patch by Jean Boussier

  * Improved documents.
    * GH-95
    * GH-241
    * GH-242
    * Reported by Akim Demaille
    * Patch by Dmitrii Babiak
    * Patch by Muhammad Abdullah

### Fixes

  * CRuby: `StringScanner#dup`: Fixed a bug that named captures and
    the `fixed_anchor` mode aren't copied. Match results such as
    `StringScanner#matched` and `StringScanner#pre_match` of the
    copied scanner were wrong when `fixed_anchor: true` is used.
    * GH-243
    * Patch by Jean Boussier

### Thanks

  * Akim Demaille

  * Dmitrii Babiak

  * Muhammad Abdullah

  * Jean Boussier

## 3.2.0 - 2026-12-13

### Improvements

  * Added a workaround for backward compatibility that accepts
    matching from the middle of a UTF-8 character again. It returns
    `nil` since 3.1.9.

    The result of matching from the middle of a character is
    undefined. We want to remove this workaround in the future. Use
    `StringScanner#getch` instead of `StringScanner#get_byte` to
    consume a character before you match a pattern.
    * GH-237
    * GH-238
    * Reported by Dan Allen

### Thanks

  * Dan Allen

## 3.1.9 - 2026-12-12

### Improvements

  * Added `StringScanner#integer_at`.
    * https://bugs.ruby-lang.org/issues/21943
    * GH-205
    * GH-212
    * GH-214
    * Patch by jinroq
    * Patch by Nobuyoshi Nakada

  * CRuby: Added support for `RUBY_TYPED_THREAD_SAFE_FREE` that is
    available since Ruby 4.1.
    * GH-211
    * Patch by Jean Boussier

  * CRuby: Added support for `rb_len_t` that is available since Ruby
    4.1.
    * GH-222
    * Patch by Hiroshi SHIBATA

  * CRuby: Added `ext/strscan/depend`.
    * GH-218
    * Patch by Hiroshi SHIBATA

  * Removed obsoleted constants:
    * `ScanError`: Use `StringScanner::Error` instead.
    * `StringScanner::Id`
    * GH-216
    * Patch by Nobuyoshi Nakada

  * Improved documents.
    * GH-203
    * GH-206
    * GH-207
    * GH-208
    * GH-224
    * GH-225
    * Patch by Earlopain
    * Patch by Burdette Lamar
    * Patch by USAMI Kenta
    * Patch by Yuki Kurihara
    * Patch by Peter Zhu

### Fixes

  * `StringScanner#charpos`: Fixed a bug that a wrong value is
    returned when the stored string is shrunk.
    * GH-215
    * Patch by Nobuyoshi Nakada

  * `StringScanner#matched_size`: Fixed a bug that a wrong value is
    returned when the stored string is shrunk.
    * GH-217
    * Patch by KBS

  * Fixed a bug that matching from the middle of a character reads
    out-of-bounds on CRuby and may not terminate on JRuby. Matching
    from the middle of a character returns `nil` now.
    * GH-219
    * GH-223
    * GH-234
    * Reported by Thomas Klemm

  * CRuby: Fixed a bug that `StringScanner#getch` and
    `StringScanner#get_byte` read out-of-bounds when the scanner uses
    `fixed_anchor: true` and the scan position is larger than
    `INT_MAX`.
    * GH-220
    * Patch by Renato Garda

  * CRuby: Fixed a bug that `StringScanner#size` and
    `StringScanner#captures` use the number of captures of the
    previous `Regexp` match after a `String` pattern match.
    * GH-221

  * CRuby: Fixed a bug that a wrong value is returned for `2**30` or
    larger length on platforms where `long` is 32 bits.
    * GH-222
    * Patch by Hiroshi SHIBATA

  * CRuby: Fixed a bug that a `String` pattern may match from the
    middle of a character with `StringScanner#scan_until`,
    `StringScanner#skip_until`, `StringScanner#check_until`,
    `StringScanner#exist?` and `StringScanner#search_full`.
    * GH-231
    * Patch by saddestmartian

  * JRuby: `StringScanner#inspect`: Fixed a bug that the singleton
    class is shown instead of the class.
    * GH-233
    * Patch by Sungmin Park

  * Fixed a broken link in documents.
    * GH-226
    * GH-228
    * Reported by Burdette Lamar

### Thanks

  * jinroq

  * Nobuyoshi Nakada

  * Jean Boussier

  * Hiroshi SHIBATA

  * Earlopain

  * Burdette Lamar

  * USAMI Kenta

  * Yuki Kurihara

  * Peter Zhu

  * KBS

  * Thomas Klemm

  * Renato Garda

  * saddestmartian

  * Sungmin Park

## 3.1.8 - 2026-03-31

### Improvements

  * TruffleRuby: Added a new implementation for TruffleRuby.
    * GH-194
    * GH-195
    * Patch by Benoit Daloze

  * CRuby: Added support for GC compaction and embedded structs.
    * GH-201
    * Patch by Jean Boussier

### Thanks

  * Benoit Daloze

  * Jean Boussier

## 3.1.7 - 2026-01-06

### Fixes

  * JRuby: Restore compatibility with JRuby 9.4 and earlier.
    * GH-185
    * Patch by Karol Bucek

### Improvements

  * JRuby: Preserve code range in substrings to avoid recalculating.
    * GH-186
    * Patch by Karol Bucek

### Thanks

  * Karol Bucek

## 3.1.6 - 2025-12-17

### Improvements

  * CRuby: Added support for write barrier.
    * GH-156
    * Patch by Daniel Colson

  * Improved documents.
    * GH-162
    * Patch by Burdette Lamar

  * Removed obsoleted methods:
    * `StringScanner#clear`
    * `StringScanner#getbyte`
    * `StringScanner#peep`
    * `StringScanner#empty?`
    * `StringScanner#restsize`

  * Deprecated `ScanError`. Use `StringScanner::Error` instead.

  * Deprecated `StringScanner::Id`.

### Fixes

  * Fixed broken link in documents.
    * GH-179
    * Patch by Berkan Ünal

  * Fixed broken markup in documents.
    * GH-180
    * Patch by Yuki Kurihara

### Thanks

  * Daniel Colson

  * Burdette Lamar

  * Berkan Ünal

  * Yuki Kurihara

## 3.1.5 - 2025-05-03

### Fixes

  * JRuby: `StringScanner#scan_integer`: Fixed a integer converting
    problem.
    * GH-150
    * jruby/jruby#8823
    * Reported by Thomas Leitner

  * JRuby: `StringScanner#scan_integer`: Added missing length check.
    * GH-152
    * GH-153

### Thanks

  * Thomas Leitner

## 3.1.4 - 2025-04-29

### Fixes

  * `StringScanner#named_captures`: Fixed an incompatible behavior
    when there are multiple same name groups.
    * GH-145
    * GH-146
    * Reported by Linus Sellberg

### Thanks

  * Linus Sellberg

## 3.1.3 - 2025-04-13

### Fixes

  * `StringScanner#scan_integer`: Fixed a bug that matched data isn't
    updated.
    * GH-130
    * GH-133
    * Reported by Andrii Konchyn
    * Patch by Jean Boussier

  * `StringScanner#scan_until`: Fixed a bug that `String` pattern
    usage set incorrect match data.
    * GH-131
    * GH-138
    * Reported by Andrii Konchyn
    * Patch by NAITOH Jun

  * `StringScanner#scan_integer(base: 16)`: Fixed a bug that `0x<EOS>`
     and `0x<NON_HEX_DECIMAL>` isn't matched.
    * GH-140
    * GH-141
    * Reported by Andrii Konchyn
    * Patch by Jean Boussier

  * Fixed a bug that `String` pattern doesn't clear named captures.
    * GH-135
    * GH-142
    * Reported by Andrii Konchyn
    * Patch by NAITOH Jun

  * `StrinScanner#[]`: Fixed a bug that `String` pattern and unknown
    capture group name returns `nil` instead of raising `IndexError`
    like `Regexp` pattern.
    * GH-139
    * GH-143
    * Reported by Benoit Daloze
    * Patch by NAITOH Jun

  * `StrinScanner#pos` and `StrinScanner#pos=`: Fixed a bug that
    position is treated as `int` not `long`.
    * GH-147
    * Patch by Jean Boussier

### Thanks

  * Andrii Konchyn
  * Jean Boussier
  * NAITOH Jun

## 3.1.2 - 2024-12-15

### Fixes

  * JRuby: Fixed a bug that `StringScanner#scan_integer` may read
    out-of-bounds data.
    * GH-125
    * GH-127

  * JRuby: Fixed a wrong `StringScanner::Version` value bug.

## 3.1.1 - 2024-12-12

### Improvements

  * Added `StringScanner#scan_byte`
    * GH-89

  * Added `StringScanner#peek_byte`
    * GH-89

  * Added support for `String` pattern by the following methods:
    * `StringScanner#exist?`
    * `StringScanner#scan_until`
    * `StringScanner#skip_until`
    * `StringScanner#check_until`
    * `StringScanner#search_full`
    * GH-106
    * Patch by NAITOH Jun

  * Improved performance.
    * GH-108
    * GH-109
    * GH-110
    * Patch by NAITOH Jun

  * Improved performance.
    * GH-117

  * Added `StringScanner#scan_integer`
    * GH-113
    * GH-115
    * GH-116

### Thanks

  * NAITOH Jun

## 3.1.0 - 2024-02-04

### Fixes

  * jruby: Fixed a bug that substring can't be used.
    * GH-86
    * GH-87

## 3.0.9 - 2024-01-21

### Improvements

  * jruby: `StringScanner#rest`: Changed to use the source encoding instead of
    `US-ASCII` for empty case.
    * GH-78
    * GH-79
    * GH-80
    * Reported by NAITOH Jun

  * jruby: Dropped support for old Joni.
    * GH-76
    * Patch by Olle Jonsson

  * jruby: `StringScanner#scan`: Stopped to use shared string for result.
    * GH-83
    * GH-84
    * Reported by NAITOH Jun

### Thanks

  * NAITOH Jun

  * Olle Jonsson

## 3.0.8 - 2024-01-13

### Improvements

  * `StringScanner#captures`: Changed to return `nil` not `""` for
    unmached capture. Because `StringScanner#[]` and `MatchData#[]`
    does so.
    * GH-72
    * Patched by NAITOH Jun

### Thanks

  * NAITOH Jun

## 3.0.7 - 2023-10-11

### Improvements

  * jruby: Added support for fixed anchor.
    * GH-57

### Fixes

  * Fixed a crash bug of `StringScanner#named_capture` on not matched
    status.
    * GH-61
    * Patch by OKURA Masafumi

### Thanks

  * OKURA Masafumi

## 3.0.6 - 2023-02-08

### Improvements

  * doc: Improved `StringScanner#rest?`.
    [GH-49]
    [Patch by OKURA Masafumi]

  * jruby: Added support for joni 2.2.
    [GH-55]

### Thanks

  * OKURA Masafumi

## 3.0.5 - 2022-12-08

### Improvements

  * Added `StringScanner#named_captures`
    [GitHub#44](https://github.com/ruby/strscan/pull/44)
    [GitHub#43](https://github.com/ruby/strscan/issues/43)
    [Patch by Eriko Sugiyama]
    [Reported by Akim Demaille]

### Thanks

  * Eriko Sugiyama

  * Akim Demaille

## 3.0.4 - 2022-07-24

### Improvements

  * Added missing license files to gem.
    [GitHub#41](https://github.com/ruby/strscan/pull/41)
    [Patch by Martin Sander]

### Fixes

  * Fixed a `StringScanner#scan` bug that may not set match result on
    JRuby.
    [GitHub#45](https://github.com/ruby/strscan/pull/45)
    [Patch by Kiichi Hiromasa]

### Thanks

  * Martin Sander

  * Kiichi Hiromasa

## 3.0.3 - 2022-05-11

### Improvements

  * Improved JRuby's release process integration.
    [GitHub#39][Patch by Charles Oliver Nutter]

### Thanks

  * Charles Oliver Nutter

## 3.0.2 - 2022-05-09

### Improvements

  * Improved documentation.
    [GitHub#32][Patch by David Crosby]

  * Added support for TruffleRuby.
    [GitHub#35][Patch by Benoit Daloze]

### Thanks

  * David Crosby

  * Benoit Daloze

## 3.0.2.pre1 - 2022-04-19

### Improvements

  * Added support for JRuby.
    [GitHub#25][Patch by Charles Oliver Nutter]

### Thanks

  * Charles Oliver Nutter

## 3.0.1 - 2021-10-23

### Fixes

  * Fixed a segmentation of `StringScanner#charpos` when
    `String#byteslice` returns non string value.
    [Bug #17756][GitHub#20][Patch by Kenichi Kamiya]

### Thanks

  * Kenichi Kamiya

## 1.0.3 - 2019-10-14

### Improvements

  * Stopped depending on `regint.h`.

### Fixes

  * Fixed a bug that a build flag is ignored when this is installed by
    `gem install`.
    [GitHub#7][Reported by Michael Camilleri]

### Thanks

  * Michael Camilleri

## 1.0.2 - 2019-10-13

### Improvements

  * Added support for `String` as a pattern. This improves performance.
    [GitHub#4]

  * Improved documentation.
    [GitHub#8][Patch by Espartaco Palma]

  * Added tests for anchors.
    [GitHub#9][Patch by Jeanine Adkisson]

  * Added support for fixed anchor mode. In this mode, `\A` matches to
    the beginning of source string instead of the current
    position. `^` matches to the begging of line instead of the
    current position.

    You can use fixed anchor mode by passing `fixed_anchor: true`
    option to `StringScanner.new` such as `StringScanner.new(string,
    fixed_anchor: true)`.

    `StringScanner#fixed_anchor?` is also added to get whether fixed
    anchor mode is used or not.

    [GitHub#6][Patch by Michael Camilleri]
    [GitHub#10]

### Thanks

  * Espartaco Palma

  * Michael Camilleri

  * Jeanine Adkisson
