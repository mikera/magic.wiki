
# Phase of compilation

## Source Loader
Source is loaded as needed and converted into one or more `String`s

## Reader

Each String containing Magic source code is parsed into a list of [[Forms]]

## Syntax Analyser

The syntactic analyser takes [[Forms]] and converts them into [[AST Nodes]].

At this point, AST notes are in "raw" form with minimal type information: just a representation of data structures and literals with source locations.

## Semantic Analyser

Raw AST nodes are converted into semantic AST nodes by a recursive expansion procedure:
- Expand the top level form
- Expand subforms

At this point, all symbolic dependencies should be known. The AST nodes are cached in the current context for later optimisation / compilation on demand. The analysis up to this point is repeated if any dependencies are modified in the context.

## Optimiser

Fully analysed AST nodes are optimised, taking advantage of:
- Type information of nodes and subnodes
- Known context information
