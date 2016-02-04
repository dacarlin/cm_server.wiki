# Siegel Lab CM modeling server roadmap 

What we want: a comparative modeling server that runs RosettaCM

## Things to do

1. Auto-updating frag picker (auto-updating NR database) 
1. Auto build of Rosetta (release branch, runs units for RosettaCM, hybridze)

## Examples and references

1. [Example flask app](http://flask.pocoo.org/docs/0.10/quickstart/)
1. [RaptorX](http://raptorx.uchicago.edu)
1. [SWISS-MODEL](http://swissmodel.expasy.org)

## Vision

Two options: 

1. You will paste in a FASTA sequence, the server will make you a homology model 
2. You will enter a PDB and a Rosetta params file of a transition state inhibitor and the server will geo mine  