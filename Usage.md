See the [Installation](https://github.com/black-sat/black/wiki/Installation) page for instruction on how to install BLACK.

Once installed, run `black --help` for a brief usage help:
```
$ black --help

BLACK - Bounded Lᴛʟ sAtisfiability ChecKer
        version 0.2.0


SYNOPSIS
   ./black [-k <bound>] [-B <name>] [--remove-past] [<file>]
   ./black --sat-backends
   ./black -v
   ./black -h

OPTIONS
   -k, --bound <bound>        maximum bound for BMC procedures
   -B, --sat-backend <name>   select the SAT backend to use
   --remove-past              translate LTL+Past formulas into LTL before
                              checking satisfiability

   <file>                     input formula file name.
                              If missing, runs in interactive mode.
                              If '-', reads from standard input in batch mode.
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

If launched without arguments, a formula is asked interactively:

```
$ black
Please enter formula: 
!(p | !p)
Parsed formula: !(p | !p)

Solving...

The formula is UNSAT!
```

The `-k` (or `--bound`) command line option sets the maximum number of iterations of the underlying algorithm (useful for very hard formulas).

The `-B` (or `--sat-backend`) option sets the SAT backend to use. The list of available backends can be retrieved by invoking `black` with the `--sat-backends` option.