# Isaac

<sup>Documentation last updated: Aug 9 2021</sup>

Undocumented

# LADX

<sup>Documentation last updated: Aug 9 2021</sup>

Undocumented

# Simple

<sup>Documentation last updated: Aug 9 2021</sup>

`bingoList` is an array of goal names. These goal names are randomly populated onto the bingo board.

# Simple (ALttP)

<sup>Documentation last updated: Aug 9 2021</sup>

The Simple generator, but only one goal starting with `Finish` is allowed on the board.

# SRL v5

<sup>Documentation last updated: Aug 9 2021</sup>

`bingoList` is a JS array with the following structure:

```json5
/**
@type {
  name: string,
  types: string[],
}[][]
*/
[
  {}, // zero-index is ignored
  // 25 difficulty buckets
  [
    // goal
    {
      // Text shown on the bingo card
      name: "",
      // Type categories; multiple goals with the same type will not show up in the same bingo
      types: [], // defaults to empty list
    },
  ],
]
```

# SRL v5 (Blackout)

<sup>Documentation last updated: Aug 9 2021</sup>

SRL v5, but instead of checking bingos for synergies, it checks the whole board (for blackout bingo).

# SRL v8

<sup>Documentation last updated: Aug 9 2021</sup>

Undocumented

Notes: Uses name/types system from SRL v5, but adds `child` tag (require `child` for `MODE="short"`, otherwise prevent all-`child` bingos), rewrite magic square generation.

# SRL v8 (Subtypes)

<sup>Documentation last updated: Aug 9 2021</sup>

Undocumented

# SynerGen

<sup>Documentation last updated: Aug 9 2021</sup>

`bingoList` is a JS object with the following structure:

```json5
/**
@type {
  bingoTypes: {
    [typeKey: string]: { Max: number },
  },
  maxScore: number,

  [goalKey: string]: {
    Desc: string,
    Diff: number,
    Types: typeKey[],
    Excludes: goalKey[],
    Synergy: (goalKey | (synergyKey: string))[],
    Score: number,
  }
}
*/
{
  // required initialization
  "bingoTypes": {
    "TypeName": {
      "Max": 5, // defaults to 5
    },
  },
  "maxScore": 0,

  // goals
  "goalKey": {
    // Text shown on the bingo card
    "Desc": "#!#key#!#", // defaults to `#!#{goalKey}#!#`
    // Difficulty bucket of the goal 1-25; a value of 0 is a wildcard that fills whatever difficulty
    "Diff": 0, // defaults to 0
    // Goal categories; a maximum number of goals with the same category are included (max chosen in `bingoTypes`)
    "Types": [], // defaults to []
    // Other goal keys that should not appear on the same board as this goal
    "Excludes": [], // defaults to []
    // Other goal keys that should be more likely to appear on the same board as this goal
    // Alternatively, synergy keys that are not goal keys; goals sharing a key are considered synergistic
    "Synergy": [], // defaults to []
    // Separate mechanism for limiting the board: the cumulative "score" is tracked for a board,
    // and the sum of all goals' score is not allowed to exceed `maxScore`
    "Score": 0, // defaults to 0
  },
}
```