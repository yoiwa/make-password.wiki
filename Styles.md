# style specifiers

## Character sets and repeat counts.

Most common-case styles of random passwords are specified with
single-character mnemonics, followed by a number representing
character counts.

 * `d16`: 16 numeric digits (e.g. `1234567890123456`)
 * `l8`: 8 lower-case characters (e.g. `abcdefgh`)
 * `a8`: 8 lowercase-or-numeric characters (e.g. `a1b2c3d4`)
 * `A8`: 8 alpha-numeric characters (e.g. `a1Ab2Bc3`)
 * `s8`: 8 ASCII printable symbols (e.g. `a1A!b2?B`)
 * `x`,`X` for hexadecimal digits
 * `B`,`b` for "BASE64" characters (original, FSSAFE variant).

There are also some character sets called by names:
for example, `[base32]` gives a character set composed of
lowercase-alphabet or digits from 2 to 7.
(e.g. `[base32]7`: `a2b3c4d`)

The currently-available names for character sets are as follows:
base32, base32upper, upper, lower (`l`), digit (`d`),
base64 (`B`), base64_fssafe (`b`), alnum (`A`),
lower_alnum (`a`), xdigit (`x`), upper_xdigit (`X`),
graph (`s`).

## Word Corpuses

There are some mnemonics for word-based passphrases.

 * `E4`: 4 random words chosen from nearly 10k-word English corpus.
   (e.g. `anyone become calendar`)  
   Lower-case `e` uses words from Basic English (2k-word).

 * `j3`: 3 random romanized Japanese words (nouns)
   (e.g. `angou butsuri cha` ... corresponding to 暗号 [cryptography]
   物理 [physics] 茶 [tea])

The currently-available names for word sets are as follows:
basicenglish, english (`e`), gutenberg10k (`E`), crossword, skey,
naist-jdic-simple (`j`), naist-jdic (`J`), jwikipedia10k.

Separators can be put before mnemonics or set names to separate words.

 * `-E4`: use hyphen between words (e.g. `anyone-become-calendar`)
 * `,j3`: use comma between words (e.g. `angou,butsuri,cha`)
 * `"@"E3`: use at-mark between words (e.g. `anyone@become@calendar`)
 * `""E3`: no spaces between words (e.g. `anyonebecomecalendar`)

Allowed separators are space, hyphen, comma, underbar, period or any
double-quoted string. Please note that use of space or
double-quotation will need single-quoting for the whole format spec
on most shell environment.  
(e.g. `make-password '""E3'` or `make-password ' J5'`)  
If no separator is given, dictionary-words are space-separated and
characters are not separated by default.

## Compound passphrases and word separators

Several specifiers can be put side-by-side to generate compound
passwords/passphrases.

 * `a8d8` (e.g. `abcdefgh12345678`)
 * `E4j3` (e.g. `anyone become calendar dictionary angou butsuri cha`)

Separators can also be put before or between compound elements.

 * `a8-d8`: put hyphen between alphabet password and digits
   (e.g. `abcdefgh-12345678`)

### Wordset subset

Wordset subset can be taken by the first characters by
circumflex like `[english^a-ex-z]` or `[j^kst]`.  (both names and
mnemonics are accepted before a circumflex).  Character-sets can
also be subset.  It is error to create a single-element or empty
set of words/characters (e.g. `[d^a-z]` (no alphabet in the digit
set), `[x^f-k]` (only `f` is contained), `[english^O]` (only
October begins with capital O)).

## Entropy specification

Entropy specifier is possibly the most important feature of this tool.
A colon followed by a decimal number at the end means the required
quality of generated passphrases in "bits". The last element of the
format is automatically repeated to meet the required entropy.

 * `E:96`: a 96-bit passphrase from English words.  (e.g. `anyone
   become calendar dollar edit france garbage hole`: 8 words)

 * `-j:40`: a short 40-bit passphrase from Japanese words, separated
   by hyphen.  (e.g. `angou-butsuri-cha-denki`)

 * `l8-d:80`: 8 lowercase alphabets, separated by hyphen, and some
   digits to meet 80-bit quality in total.
   (e.g. `abcdefgh-1234567890123`: 13 digits after alphabets)

 * `-x4:128`: repeated set of 4 hexadecimal digits up to 128 bits.
   (e.g. `0123-4567-89ab-cdef-1234-5678-9abc-def0`)

## Character combination set

`{charsets}` specifies a character-combination set.  `Charsets` is
a list of specifications for character-based sets, each of which
can optionally be followed by a number.  Each element specifies
that a generated password may contain characters from that set, and
must contain the specified number of characters specific in that
set.  Two character-based sets in the specification can have
over-wrapping characters, provided that either one of these wholly
contains the other (duplications are automatically subtracted).
The length of the generated password is specified either by a
length or an entropy specification, specified outside the brace.
(yes, entropy is automatically computed!)

Some examples: `{d1a1A1}10` specifies that the generated password
is 10 characters, with one or more digits, one or more lower-case
alphabets, and one or more capital alphabets.  
(`A1` here means that characters contained in `A` but not in `a`
and `d` (i.e. only capitals) must appear at least once.
Accordingly, `a1` means at least one lower-case which are
unshared with `d`, and `d1` means at least one digit.)

`{daA}10` is effectively equivalent to `A10` (at least zero digits,
lower-cases and capitals...), and `{X1x1}10` is error (capital
hexadecimals and lower-case hexadecimals are only partially
overlapping.)

Some useful combinations are as follows:

 * `{Ad1}10` ... alphanumeric password with at least one digit (`abcd0efghi`)
 * `{A1a1d1}10` ... password containing all lower-case, capital and digits (`abCD0efg1HI`)
 * `{A1a1d1s1}10` ... also containing a symbol or more (`abc0e!1Fg$`)

_Note: obviously, all of example outputs above are *intentionally* non-random at all.  Never use these as passphrases!_
