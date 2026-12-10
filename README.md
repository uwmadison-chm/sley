# sley
Standards and R-based tooling to organize human subjects research data, and take advantage of that organization

## Background

For all of the diversity in human subjects studies, there's a lot of similarity in how studies are designed and collected -- you collect data from a set of participants. Sometimes you collect each type of data once; sometimes you do at multiple events over a period of days, months, or years. Sometimes you have data from questionnaires, sometimes from behavioral tasks, sometimes from biological samples or imaging. But overall, you have a set of things you measure, and a number of times you measure them, from a set of people.

There's no one correct way to store this data. You might get it with one participant per row, per event. Or one file per participant, with individual responses as rows. Or any number of variants of this. In a large study, you'll probably have many different arrangements all piled together. At the same time, there's a set of fairly normal things you might want to _do_ to this data. You might want to score your questionnaire measures to calculate aggregate scores for things like depression, or figure out mean reaction time on different sorts of task trials. Doing a variety of fairly standard quality checks -- both for participant behavior and the correctness of your own processes -- is wise.

And then at analysis time, you once again want to do generally fairly standard things -- run regression analyses between variables, look for changes over time by group, and so on. It sure is nice if you can easily see things like "Is this change driven by one group? Or one question in the set of questions?" And for your charts and tables to get nice labels. And sometimes you'll want to see, say, 

And of course it's very helpful if all your processes are organized enough to be easy for humans (and LLMs) to understand and verify.

But! Because all of the data is shaped differently and has different weirdnesses, actually _doing_ processing and analysis involves a ton of work just manipulating different data. And it is super common for analysis scripts to mix preprocessing and shaping with analysis steps, so the scripts get complex. And because the mechanics of bringing metadata and structure forward in these scripts is awkward, that information tends to get lost in the mix and needs to be retrieved later and... well... 

_It's hard, innit._

## Okay so here's the pitch part of this TED talk

Sley provides a strongly-opinionated way to organize your data, in order to make it easy to do these things. It also provides functions to make this easier to do. If you're familiar with [the BIDS standard](https://bids.neuroimaging.io/) and tools such as [MRIQC](https://mriqc.readthedocs.io/en/stable/) from the neuroimaging world, you should feel at home in sley. It's also inspired by [the Psych-DS standard](https://psych-ds.github.io/) though sley is quite a bit more prescriptive. Sley is written in R, and uses Tidyverse libraries and conventions.

## Basic principles for data organization

- Each column contains one thing being measured. Columns might include things like "Question 3 of the Big Five Personality Inventory" or "Which button was pressed in a Stroop task?"
- Each row contains one measurement. A row might include "Baseline questionnaires for participant 10593" or "Trial 43 of participant 831's Stroop task."
- Each row will also contain enough information to locate it in the overall dataset -- for a simple "we're giving some questionnaires to people one time" design, you might just have participant ID as an identifier. For a study where you're collecting experience sampling data before and after an intervention, rows might be identified by the combination of participant ID, event, and EMA number.
- Data can (and usually should) be spread across many files; lots of small files are easier to manage than one giant file.
- sley expects you to format your data to fit its organization, and the organization you've defined for your study's data. It should refuse to import mismatching data rather than trying to guess where things fit. Mistakes in data import lead to mistakes in analysis.

## Things you should (relatively) easily be able to do

- Score questionnaire data, run a factor analysis for all self-report measures, do a group-by-time change for a measurement, and see the text of the single items that are driving the difference.
- Run quality checks like the ones in R's `careless` package on self-report data
- See distributions of data for measures, and where participants' data generally falls (eg, is a participant an outlier on all measures?)
- Plot the distributions of task reaction times
- Build a combined masterfile of all data on a nightly basis using a script
- Convert raw data into a de-identified dataset with identifying columns dropped and timestamps replaced with time offsets at a specified granularity
- Feed data to modeling tools, produce figures for publication

## Inspirations

As mentioned before, we're drawing on the work of the BIDS and Psych-DS groups; we're also basing this experience gained from our own Scorify and Masterfile packages.

## "Sley?"

A sley (or "reed") is the part of a loom that holds the warp threads in order while weaving. This package aims to do the same for the different threads of your research data. "Reed" sounds too much (eg, identical to) "read" and anyhow: _Sley, queen._
