# JSON data format

Data format for a single passphrase, used in both make-password and
make-password-sheet is like following:

``` JSON
[
    { "entropy": 41.3594000115385,
      "hint": "[zero 0][one 1]234567",
      "password": "12345678",
      "separator": false },
    { "entropy": 0.0,
      "hint": "-",
      "password": "-",
      "separator": true },
    { "entropy": 41.3594000115385,
      "hint": "abcdefgh",
      "password": "abcdefgh",
      "separator": false }
]
```

A data for single passphrase is an array of passphrase elements.

Each element is an object containing the following keys:
  * "password": a word element in passphrase.
  * "hint": a description or pronunciation hint about the above password.
  * "entropy": an entropy contained in this element, in bits.
  * "separator": a boolean whether the element is pattern-fixed or randomly-generated.
  * Other keys may appear in the future.

The `--json` option of make-password-sheet expects this format.

Data exported by the `--json` option of make-password is like following:

``` JSON
{
    "diag": "Entropy computation: 5.170 * 8 = 41.359 bits\nEntropy computation: 5.170 * 8 = 41.359 bits\nEntropy computation: total generated entropy 82.719 bits",
    "elements": [
        [
          { "entropy": 41.3594000115385,
            "hint": "[zero 0][one 1]234567",
            "password": "01234567",
            "separator": false },
          { "entropy": 0.0,
            "hint": "-",
            "password": "-",
            "separator": true },
          { "entropy": 41.3594000115385,
            "hint": "abcdefgh",
            "password": "abcdefgh",
            "separator": false }
        ],
        [
          { "entropy": 41.3594000115385,
            "hint": "[zero 0]246[eight 8]135",
            "password": "02468135",
            "separator": false },
          { "entropy": 0.0,
            "hint": "-",
            "password": "-",
            "separator": true },
          { "entropy": 41.3594000115385,
            "hint": "ijk[lower l]mnop",
            "password": "ijklmnop",
            "separator": false } ],
     ],
    "entropy": 82.718800023077,
    "passwords": [
        [ "01234567-abcdefgh",
          "[zero 0][one 1]234567-abcdefgh" ],
        [ "02468135-ijklmnop",
          "[zero 0]246[eight 8]135-ijk[lower l]mnop" ],
    ]
}
```

The data is an object containing the following keys:
  * "diag": a string containing any diagnostic messages.
  * "elements": an array of data for passphrases, in the format described above.
  * "entropy": a total entropy contained in each passphrase, in bits.
  * "passwords": a array of (passphrase, hint) pair of strings.
  * Other keys may appear in the future.
