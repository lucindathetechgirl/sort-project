# sort-project

Hi, This is my CS50 sorting project. The idea is to take three compiled sorting programs and figure out how they behave just by timing them on different inputs.

## What's in here

- `sort1`, `sort2`, `sort3`: the compiled programs from CS50 (not my code)
- `*.txt` files: lists of numbers with 5,000, 10,000, or 50,000 lines, arranged sorted, reversed, or random
- `answers.txt`: my answers and explanations

## How to run it

Run a program on an input file like this:

```
./sort1 random10000.txt
```

To see how long it takes, use `time` and send the output to `/dev/null` so only the timing shows:

```
time ./sort1 reversed10000.txt > /dev/null
```

## Notes

- Small inputs run so fast that the timings can be noisy, so bigger files give clearer results.
- The `real` number in the output is the one to look at.
