# This is the dnamatch-tools wiki.

It's a place for feedback, discussion, collaboration, ideas, suggestions, etc.

## Current project status:

I've used my own data files (myself and two parents at three testing companies) to produce a combined and extended kit for myself, which I uploaded to gedmatch. The resulting kit had far greater coverage and eliminated almost all
of the matches that previously had poor overlap. I will fix defects and accept contributions to this project. Feel free to edit this wiki.

In one case I'm looking into, a split segment with a matching person became one segment, and an additional segment emerged. Results from my own trials have been very good.

Not much testing has been done with phasing. I am corresponding with Dr. Tim Janzen about how to best test and utilize the phased results.

I don't know of defects, but as this project is in very early stages, you may expect some issues when running it. All feedback is welcome.

## Technical discussion

The input file is a simple .csv. Most of the testing companies use a similar format. This means the programs here will likely support your data file "out of the box" and if not, it may be a few simple changes to get it to work.

The basic columns in the data file are RSID,CHR,POS,ALLELES.
The alleles are sometimes separated into two columns, and sometimes they are merged together (e.g. "AT"), depending on the testing company. If your data file looks like this, chances are high that these programs will support it.

X, Y, and MT are potentially problematic. These chromosomes are labeled variously by different companies.
If there's Y and/or MT apparently present in the input, they are labeled this way in the output.
Anything representing X is labeled as '23' regardless of what it was in the input.

If you have a problematic data file that won't upload somewhere, you may be able to run it through combine-kits.py, listing only that file as input. A new file will be written that might upload OK.

## More to come

I have other ideas, and I will likely add more tools. Stay tuned!