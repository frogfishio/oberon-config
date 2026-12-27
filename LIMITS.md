# Limits

This page gives the reason for each number that stands in the code. None of them can be changed by a program, except that every
setting has its own limits in the schema.

## settings
- Value: 256
- Why: a `Schema` and a `Settings` are plain values with an array of this size, so that they can be assigned and kept without
  closing them. A setting is found by comparing the keys one after the other, and a clash of two declarations is looked for between
  all pairs. Both are cheap for some hundred settings and not for many thousand. Lists of any length belong in a section.
- At the limit: one more is a mistake in the schema. `Check` and every load give `InvalidSchema` with "there are more than 256
  settings".

## supplied-values
- Value: 512
- Why: a setting takes at most one variable and one override, so this is twice the number of settings. More can only be repeated
  values, unknown keys or variables that the schema does not name.
- At the limit: `Load` gives `TooLarge` with "more than 512 values are supplied". None is dropped in silence.

## length-of-a-key
- Value: 256
- Why: an error repeats the key and the name of the variable or the file, and has to stay a readable line in a log. The same number
  bounds the list of choices in an error.
- At the limit: a longer key or variable name in the schema is `InvalidSchema`. In an error a longer name is cut and ends in "...".

## length-of-a-value
- Value: 65536
- Why: a variable and an option on the command line have to be able to hold what the schema allows. Linux takes at most 131,071
  bytes for one of them, and 65,536 ASCII characters fit into that with any name and key. A list of choices has the same limit,
  because each choice is compared with all others.
- At the limit: a longer value in a variable or an override gives `TooLarge`. A text or a list of choices that is declared longer is
  `InvalidSchema`. A text in the file is held to the limit of its setting and gives `InvalidRange`.

## longest-word
- Value: 5
- Why: the longest word for a Boolean is `false`. A longer text is wrong anyway and need not be turned to small letters.
- At the limit: a longer text gives `WrongType`.

## size-of-the-file
- Value: 16777216
- Why: the whole file is read into memory. This keeps a wrong path, such as that of a disk image, from filling it. It is also the
  default of `@oberon/toml`, whose defaults for depth and number of values apply as well.
- At the limit: `Config.System` gives `TooLarge`, and so does `Config.Load` for bytes that were handed in.

## shown-characters
- Value: 40
- Why: an error repeats a wrong value so that a person recognizes it. Any whole number or real that the library writes fits into 40
  characters. A longer text would hide the rest of the sentence.
- At the limit: the value is cut and ends in "...".
