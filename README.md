# Anagram Buckets

Group distinct words sharing the same alphabetic characters, ignoring case and punctuation. Keep first-occurrence ordering.

## Run locally

Use Python 3.11 or newer. All dependencies are in the standard library.

~~~sh
python main.py
python main.py example.json
python test_main.py
~~~

Copy the sample to a file outside this repository to try your own values. Pass its path to the program or use `python main.py -` to read JSON from standard input. The program writes its result to standard output. It makes no network calls.

## Example input

~~~json
[
  "Listen",
  "silent",
  "stone",
  "tones",
  "yes"
]
~~~

## Expected output

~~~json
[
  [
    "Listen",
    "silent"
  ],
  [
    "stone",
    "tones"
  ]
]
~~~

## Second case

For this input

~~~json
[
  "test",
  "test"
]
~~~

the result is

~~~json
[]
~~~

## Reuse

Import `analyze` from `main.py` to call the same logic on a decoded JSON value. Match the field names, types and units in the examples. The tests check both cases above. The examples use illustrative data.
