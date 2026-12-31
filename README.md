# guess-it

## Usage

You will first need copy the `student/` folder (provided by the student) in
which you will see the student guessing program along with a file called
`script.sh`. This file should be an executable shell script that runs the
student program if you are in the root folder `guess-it/`. The filesystem
should look somethings like this:

```console
─ guess-it/
├── ai/
│   ├── big-range
│   └── ...
├── index.html
├── index.js
└── ...
└── student/
    ├── ...
    └── script.sh

```

To test the student program, these commands should be ran to have the
dependencies needed and to start the webpage on the port 3000:

```console
docker compose up
```

After opening your browser of preference in the port
[3000](http://localhost:3000/), if you try clicking on any of the `Test Data`
buttons, you will notice that in the Dev Tool/ Console there is a message which
tells you that you need another guesser besides the student.

Adding a guesser is simple. You need to add in the URL a guesser, in other
words, the name of one of the files present in the `ai/` folder:

```console
?guesser=<name_of_guesser>
```

For example:

```console
?guesser=big-range
```

After that, choose which of the random data set to test. After that you can
wait for the program to test all of the values (boooooring), or you can click
`Quick` to skip the waiting and be presented with the results.

Since the website uses big data sets, we advise you to clear the displays
clicking on the `Clean` button after each test.

---

## Student implementation — Zone01

The `student/` directory contains a statistical range predictor written in Go. The surrounding benchmark, datasets and comparison guessers form the evaluation harness; this section documents the student implementation separately.

### Algorithm

1. Read one observed numeric value at a time from standard input.
2. On the first observation, return the range `1 1000`.
3. For subsequent observations, estimate a range using the running mean and population standard deviation of all observed values.
4. Shift the interval upward or downward according to the most recent value relative to the mean.
5. Clamp the endpoints to 1–1000 and print two integers separated by a space.

This is a heuristic estimator, not a trained AI model or guaranteed prediction. It retains all observed values and recalculates statistics as the stream grows.

### Run the student program independently

The module declares Go 1.22.3. Enter the module directory before running it:

```bash
cd student
printf '50\n60\n55\n' | go run .
```

The student program consumes standard input and emits a range on each valid observation. The existing Docker harness expects `student/script.sh` from the repository root; if the script cannot locate the module, run the student program independently as shown above.

### Components

| Path | Responsibility |
| --- | --- |
| [student/main.go](student/main.go) | Input stream and range estimation |
| [student/functions/](student/functions/) | Statistical functions |
| [student/script.sh](student/script.sh) | Harness launcher |
| [ai/](ai/) | Provided comparison guessers |
| [data_sets/](data_sets/) | Benchmark input sequences |
| [server.js](server.js), [index.js](index.js) | Evaluation server and browser interface |

The comparison harness is a separate educational evaluation component; the student algorithm does not claim ownership of the benchmark or its prebuilt guessers.
