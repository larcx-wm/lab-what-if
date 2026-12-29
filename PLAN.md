# Lab what if

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
A model learned from real lab runs that predicts how an experiment, sample or cell will turn out.

## Has anyone done it?
Taken. Yes for cells: Noetik licenses a cell simulator it calls a world model to GSK, and PerturbMind AI has released AlphaCell 1.0 Pro; for multi-step materials processing one company has a project but no product, and for rehearsing a wet-lab bench run I found no company, only research code that flags pipetting failures.

## What is still missing
A tool that takes a planned bench run and predicts beforehand where thick liquids, bubbles or clumps will ruin it, and a shipped tool that predicts a material sample's state after each processing step for any recipe. Neither was found, and I found no buyer asking for either. According to the AEGIS paper, Hamilton and Tecan machines already sell pressure-based checks during pipetting, so the gap is mostly on cheap open robots. Not checked: Hamilton's own page and Noetik's press release were blocked, so those facts come from the AEGIS paper and a trade news site. The Rhaister claim is the vendor's own.

## The simplest thing people would do instead
For cells: very simple formulas or looking up similar past experiments. A Nature Methods study found none of seven deep learning models beat deliberately simple baselines (https://pmc.ncbi.nlm.nih.gov/articles/PMC12328236/), and a December 2026 preprint claims top results with a tiny lookup-and-rescale method that needs no pretraining (https://arxiv.org/abs/2612.04139). For materials: statistical search over recipe settings. For the bench: a rule-based digital copy, as in Google's VERID, plus camera error checks. I found no head-to-head test for materials or the bench.

## How it could be tested
Needs real robots, people or private data. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
