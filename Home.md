# This is the dnamatch-tools wiki.

It's a place for feedback, discussion, collaboration, ideas, suggestions, etc.

## Keywords

matchlist DNA AncestryDNA spreadsheet chromosome download python script genetic genealogy utility csv FamilyFinder 23andMe MyHeritage ancestry  gephi graph network tree gedmatch autosomal matching html web programming

## Summer 2023

Because 23andMe limits the number of matches it shows me, I've been occasionally downloading the match and segment data. This arrives as a .csv file. Then I merged all of the old .csv files into one. I use merge-csv found here to put all of those .csv files together.
I see a user story here that is not quite handled well by merge-csv.
If one of my matches updates some information, he/she shows up as a new row of spreadsheet data. In merge-csv, identical rows are de-duplicated. But if a column is different in the refreshed data, the whole row is seen as a different row.
The user story would be something like "as a tester at <company> I have downloaded various copies of my matches over time, and I want to merge them into one unified list, keeping only the most recent data if any of my matches have updated their basic information in the different revisions of these match lists, so I have the most recent and complete information I can have".

Is there any interest in this user story?

## Spring 2023

This site is still relevant, and I use the tools daily.
For AncestryDNA match downloads to a spreadsheet, new matches can be captured by listing newest ones first, then using the sniff-ancestry program with the matches that show up at the top of the list.

## Winter 2022

Some methods of graphing clusters of matches, e.g. from Ancestry, involve putting names manually into spreadsheets. Using the name of the person seems to be problematic because names are not unique identifiers. I also have this problem with Family Finder matches, because even though I can download the match list as a .csv file, there is no unique identifier available. If two people match someone named John Doe, there is no way to tell if it's the same person. I've run across many instances of duplicate names. With a large database of people and the possibility that users will use initials or aliases instead of an actual name, the problem gets worse. sniff-ancestry.py does not have this issue because the match list includes a unique identifier, which gets saved in the spreadsheet.

A request was made to port sniff-ancestry to MyHeritage. I'm not sure what this means, since it's already possible to download MH match lists (and segment lists, which is cool and useful). Need some more info.

sniff-ancestry.py: a few minor issues have been fixed, and there is some validation it's working for people.

sniff-ff.py: I have this script for pulling matches out of Family Finder match lists, into a format that's more directly usable by gephi et al. However, I'm not pushing out this version yet because there's a difficult issue with duplicate names. There can be multiple instances of people with the same name in the match lists.

## Technical discussion about merging DNA raw data

The input file is a simple .csv. Most of the testing companies use a similar format. This means the programs here will likely support your data file "out of the box" and if not, it may be a few simple changes to get it to work.

The basic columns in the data file are RSID,CHR,POS,ALLELES.
The alleles are sometimes separated into two columns, and sometimes they are merged together (e.g. "AT"), depending on the testing company. If your data file looks like this, chances are high that these programs will support it.

X, Y, and MT are potentially problematic. These chromosomes are labeled variously by different companies.
If there's Y and/or MT apparently present in the input, they are labeled this way in the output.
Anything representing X is labeled as '23' regardless of what it was in the input.

If you have a problematic data file that won't upload somewhere, you may be able to run it through combine-kits.py, listing only that file as input. A new file will be written that might upload OK.

## Technical discussion about sniff-ancestry

At present, the company does not provide any way to directly download match lists. So one needs to get creative. If the match list is displayed in a web page, it's possible to pull out the information.

The script parses the .html, looking for certain tags and keywords. This approach means that anything you see on the screen could,
in theory, be pulled out into a spreadsheet.
Because it's parsing based on strings and tags that could change in the future, this script could break.
If it breaks due to web page updates and layout changes, it should be easy to fix.
There are some .html reformatters that introduce indentation and white space, making it easier to open the .html in an editor.
The only approach I know is open the .html, find the section that has the information you want, and adjust the matching in the script
to pick up the new format.

The script uses a python module called Beautiful Soup. This module reads the .html and simplifies searching through it.
The script also requires python3. Some installations of python may still be python2, which is old. If you can run
python3 and you can import bs4 with the lxml parser, the script should run for you. Everything else in the script is pretty standard.
If anything is missing at runtime, just run `pip install <missing thing>` to get it.

## Using queries in ff-matchgraph

ff-matchgraph builds a sqlite database from the input files (match lists). Then it's possible to run various SQL queries. For example,
if the match lists represent a set of probably-related people, show the match names of all of the people who match more than one person
and one of those is the person whose ID is 59 in the people table:

<pre>
sqlite> select p.name,sum(e.cm),count(e.cm)
   from edges e
   inner join people p on p.rowid=e.target
   where e.source in
       (select rowid from people where kit in ('12476','143377','152715','155105','214101','249948','25289','301228'))
   and p.rowid in
       (select target from edges where source=59)
   group by e.target having count(e.cm) > 1 and sum(e.cm) < 500
   order by 2
   limit 10;
+-----------------------------+-----------+-------------+
|            name             | sum(e.cm) | count(e.cm) |
+-----------------------------+-----------+-------------+
| Carol Wolfe                 | 19.01     | 2           |
| C S                         | 20.8      | 2           |
| M K                         | 21.38     | 2           |
| Mr. Steve Ransom Payne      | 22.47     | 2           |
| THOMAS BEAVER               | 23.11     | 2           |
| Mrs. Margaret Jane Annis    | 23.13     | 2           |
| Regina May Max Endis        | 23.28     | 2           |
| Harley Wilson               | 23.67     | 2           |
| James Smith                 | 23.93     | 2           |
| Jerry P Williams            | 23.94     | 2           |
+-----------------------------+-----------+-------------+
</pre>

## Older notes

Gedmatch has imlemented "super kit" for Tier 1 users. In many cases, that may be your best option besides combine-kits.py. You can now upload your separate data files to gedmatch without using combine-kits.py, combine them into a "super kit" on the Gedmatch site, and then mark all of the individual kits as "research" so they don't show up in public searches.

combine-kits user stories are still valid, however. You may wish to have access to the combined kit for other reasons, or you may want to see the raw data resulting from combining kits. There have also been many reports of "incompatible" data files that won't upload to gedmatch. These "incompatible" data files may be fixed by running combine-kits.py on the single data file that's failing. The output is likely to be "clean" and upload OK to gedmatch.

I've used my own data files (myself and two parents at three testing companies) to produce a combined and extended kit for myself, which I uploaded to gedmatch. The resulting kit had far greater coverage and eliminated almost all
of the matches that previously had poor overlap. I will fix defects and accept contributions to this project. Feel free to edit this wiki.

In one case I'm looking into, a split segment with a matching person became one segment, and an additional segment emerged. Results from my own trials have been very good.

Not much testing has been done with phasing. I am corresponding with Dr. Tim Janzen about how to best test and utilize the phased results.

I don't know of defects, but as this project is in very early stages, you may expect some issues when running it. All feedback is welcome.

## Winter 2021

A tool for getting match lists into a spreadsheet, sniff-ancestry.py, is new. A companion, merge-csv.py, is helpful in putting multiple match list spreadsheets into one merged list.

Also opened up the discussion forum as a place to ask questions and correspond about experiences.


## More to come

I have a parser that reads Dante Labs .vcf files but don't have enough validation it's working properly. If you're interested in this topic, please contact me.

I have other ideas, and I will likely add more tools. Stay tuned!