See the [Installation](https://github.com/black-sat/black/wiki/Installation) page for instruction on how to install BLACK.

Once installed, run `black --help` for a brief usage help:
```
$ black --help

BLACK - Bounded Lᴛʟ sAtisfiability ChecKer
        version 0.4.0


SYNOPSIS
   ./black [-k <bound>] [-B <backend>] [--remove-past] [-m] [-o <format>] [-f
           <formula>] [<file>]

   ./black [--dimacs <file>] [-B <backend>]
   ./black --sat-backends
   ./black -v
   ./black -h

OPTIONS
   -k, --bound <bound>        maximum bound for BMC procedures
   -B, --sat-backend <backend>
                              select the SAT backend to use

   --remove-past              translate LTL+Past formulas into LTL before
                              checking satisfiability

   -m, --model                print the model of the formula, when it exists
   -o, --output-format <format>
                              Output format.
                              Accepted formats: readable, json
                              Default: readable
   -f, --formula <formula>    LTL formula to solve
   <file>                     input formula file name.
                              If '-', reads from standard input.
   --dimacs <file>            treat the input file as a DIMACS file and show
                              the output in DIMACS format

   --sat-backends             print the list of available SAT backends
   -v, --version              show version and license information
   -h, --help                 print this help message
```

The tool accepts a file name as a command line argument, and checks the 
satisfiability of the LTL formula contained in the file:

```
$ black benchmarks/formulas/future_only/acacia/demo-v3/demo-v3/demo-v3_1.pltl 
SAT
```

Alternatively, a formula can be directly given on the command line with the 
`-f`/`--formula` option:
```
$ black -f 'G F p'
SAT
```

With the `-m`/`--model` option, you ask BLACK to print a model of the formula,
if it exists:
```
$ black -m -f '!q & G F p'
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
$ black -m -o json -f '!q & G F p'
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

The `-k` (or `--bound`) command line option sets the maximum number of iterations
of the underlying algorithm (useful for very hard formulas).

The `-B` (or `--sat-backend`) option sets the SAT backend to use. The list of 
available backends can be retrieved by invoking `black` with the `--sat-backends` option.

To directly invoke one of the SAT backends on a propositional problem, you can pass the
`--dimacs` option. In that case, the input file is parsed as a DIMACS file an directly
solved by the selected backend.
