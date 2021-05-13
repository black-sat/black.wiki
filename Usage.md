See the [Installation](https://github.com/black-sat/black/wiki/Installation) page for instruction on how to install BLACK.

Once installed, run `black --help` for a brief usage help:
```
$ black --help

BLACK - Bounded Lᴛʟ sAtisfiability ChecKer
        version 0.5.0


SYNOPSIS
   ./black solve [-k <bound>] [-B <backend>] [--remove-past] [-m] [-o <fmt>]
           [-f <formula>] [<file>]

   ./black check -t <trace> [-e <result>] [-i <state>] [--verbose] [-f
           <formula>] [<file>]

   ./black dimacs [-B <backend>] <file>
   ./black --sat-backends
   ./black -v
   ./black -h

OPTIONS
   solving mode: 
       -k, --bound <bound>         maximum bound for BMC procedures
       -B, --sat-backend <backend> select the SAT backend to use
       --remove-past               translate LTL+Past formulas into LTL before
                                   checking satisfiability

       -m, --model                 print the model of the formula, if any
       -o, --output-format <fmt>   Output format.
                                   Accepted formats: readable, json
                                   Default: readable
       -f, --formula <formula>     LTL formula to solve
       <file>                      input formula file name.
                                   If '-', reads from standard input.

   trace checking mode: 
       -t, --trace <trace>         trace file to check against the formula.
                                   If '-', reads from standard input.
       -e, --expected <result>     expected result (useful in testing)
       -i, --initial-state <state> index of the initial state over which to
                                   evaluate the formula. Default: 0

       --verbose                   output a verbose log
       -f, --formula <formula>     formula against which to check the trace
       <file>                      formula file against which to check the
                                   trace

   DIMACS mode: 
       -B, --sat-backend <backend> select the SAT backend to use
       <file>                      DIMACS file to solve

   --sat-backends                  print the list of available SAT backends
   -v, --version                   show version and license information
   -h, --help                      print this help message
```

The tool operates in three modes### , determined by the given subcommand.

## black solve

This is the main modality of the tool: the LTL satisfiability checker!
The tool accepts a file name as a command line argument, and checks the 
satisfiability of the LTL formula contained in the file:

```
$ black solve benchmarks/formulas/future_only/acacia/demo-v3/demo-v3/demo-v3_1.pltl 
SAT
```
If the filename is `-`, `black` reads the formula from the standard input.

Alternatively, a formula can be directly given on the command line with the 
`-f`/`--formula` option:
```
$ black solve -f 'G F p'
SAT
```

With the `-m`/`--model` option, you ask BLACK to print a model of the formula,
if it exists:
```
$ black solve -m -f '!q & G F p'
SAT
Model:
- t = 0: {￢q}
- t = 1: {p} ⬅︎ loops here
```

In the output, at each time step the list of literals of each state is shown.
If a proposition letter is missing from a state, it means its truth value at that
state is not important for the satisfaction of the formula. If the found model
is infinite, the `⬅︎ loops here` mark signals the begin of the periodic part of 
the model. In the example above, the found model is `￢q,p,p,p,p,p,p,....`.

The `-o`/`--output-format` option lets you select the output format to be used to 
print the results. The default is `readable`, which is the human-readable format
shown in previous examples. The other available option is `json`, which is handy
when you have to parse the result.

```
$ black solve -m -o json -f '!q & G F p'
{
    "result": "SAT",
    "k": 0,
    "model": {
        "size": 2,
        "loop": 1,
        "states": [
            {
                "p": "undef",
                "q": "false"
            },
            {
                "p": "true",
                "q": "undef"
            }
        ]
    }
}
```

The `-k`/`--bound` command line option sets the maximum number of iterations
of the underlying algorithm (useful for very hard formulas).

The `-B`/`--sat-backend` option sets the SAT backend to use. The list of 
available backends can be retrieved by invoking `black` with the `--sat-backends` option.

## black check

In this mode, the solver checks that a given trace is indeed a model for the given
formula. The formula is given as a file or as a command-line argument with the `-f`/`--formula`
option, as with `black solve`. The trace is given as a file with the `-t`/`--trace` option (which is required).
For the formula or the trace file (but not both), if the filename is `-`, the tool reads from
standard input.

The trace file is read in the same format give in output by `black solve` with the `-o json` option.
This means the `black check` option can be used to directly validate the output of the solver,
for example:

```
$ black solve -m -o json formula.pltl > trace.json
$ black check -t trace.json formula.pltl
TRUE
```

Or, more compactly:

```
$ black solve -m -o json formula.pltl | black check -t - formula.pltl
TRUE
```

In the trace checking mode, a few other options are available.

The `-i`/`--initial-state` option sets the index of the state over which to evaluate the formula.
The default is zero. For example, `black check -t trace.json -f 'G F p' -i 2` checks the `G F p` formula
over the third state of `trace.json` (indexes start at zero).

The `-e`/`--expected` option is useful when validating the output of the solver, as in BLACK's test suite.
It accepts as arguments either `SAT` or `UNSAT`, and checks whether the answer reported in the trace file
is the same. 

The `--verbose` option turns on a verbose log of evaluations of the subformulas that lead the trace checker
to give a certain answer. It is useful for debugging.

Example:
```
$ black solve -m -o json -f 'p | !p' | black check -t - -e UNSAT -f 'p | !p'
MATCH
```

In trace checking mode, `black` returns a non-zero status code whenever the checking fails, useful in shell scripts.

## black dimacs

In the DIMACS mode, the input file is parsed as a DIMACS file an directly
solved by the selected backend. The `-B`/`--sat-backend` option selects the backend among the ones available, which
can be listed with the `--sat-backends` option. 


