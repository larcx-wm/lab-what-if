# What was found: Lab what if

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Taken.

## Signs anyone wants it
Moderate. Several drug companies invested in PerturbMind AI (https://news.pedaily.cn/202610/571101.shtml). Innovate UK and a manufacturer back the Intellegens project (https://intellegens.com/world-models-the-next-materials-blockbuster/). Medra sells lab robots that already advertise camera-based error detection (https://www.medra.ai), which shows bench errors matter. I found no buyer asking specifically for a learned bench rehearsal.

## Who might pay
Drug company discovery teams for the cell version; process engineers at alloy, cutting-tool, battery or coating makers for the materials version; makers and users of lab robots for the bench version.

## What the second check changed
The status stays, but the first answer missed its strongest proof and part of the prior work. (1) Noetik calls its OCTO model 'a world model for cancer biology' and has a paying buyer: GSK signed a five-year, non-exclusive licence with $50 million in upfront and near-term payments, and the model was delivered by late August 2026. PerturbMind is weaker proof, because its article speaks of planned services and prototype systems. (2) Synthesize Bio also predicts how gene activity responds to a treatment, though its product is behind a waitlist. (3) The first answer found nothing on failures during a bench run, but AEGIS, open-source code tested on a real pipetting robot, flags missing tips and partial dispenses from camera frames using what it calls a 'PCA world model'. It scores how unusual the frames look and does not predict a planned run. (4) The simple alternative looks stronger than first reported: Tahoe, which itself sells cell data and models, released a plain statistical model that trains in seconds and says it beats the complex virtual cell models. Promise drops from 3 to 2 because the part with money is taken, simple methods win there, and the open bench part has no known buyer and is partly covered by pressure sensors.

## Closest matches
- [Noetik, OCTO and OCTO-VC](https://www.noetik.ai/octo) (company, near): Presents OCTO as 'a world model for biology', trained on tumour samples measured in its own lab, and meant to answer what-if questions about how a change would affect a patient's biology; it learns from still tissue samples, not from before-and-after experiments.
- [Noetik and GSK licence, first milestone](https://www.synbiobeta.com/read/noetik-achieves-first-milestone-in-landmark-gsk-collaboration) (company, near): Reports that OCTO-VC was delivered to GSK under a five-year licence with $50 million in upfront and near-term payments, and that GSK teams use it to run virtual cell experiments.
- [Synthesize Bio, GEM and VERDICT](https://www.synthesize.bio) (company, near): Offers a model trained on 800,000 bulk gene-activity samples and 400 million single cells that predicts drug response and then forecasts clinical trial results; the page does not call it a world model, and the product site shows a waitlist.
- [AEGIS](https://arxiv.org/abs/2607.15620) (open source, near): Checks a pipetting robot's script before the run, then uses a simple learned model of normal pipette images to flag missing tips and partial dispenses during the run on a real Opentrons OT-2; it caught only 2 of 6 air bubbles and struggles with clear liquid.
- [Tahoe, Rhaister](https://www.tahoebio.ai/news/rhaister-and-emerald-bay-blog) (company, near): Released a small statistical model, trained in seconds, that predicts how cells respond to drugs and that the company says beats leading virtual cell models; this is evidence for the simple alternative.
- [yaniguan/stepbot and yaniguan/auto-lab](https://github.com/yaniguan/stepbot/issues/57) (open source, near): A one-person code project whose December 2026 issue, marked done, describes a JEPA-style model of a pipetting robot's deck (volumes, tips, temperatures) used to plan moves; the repository had 0 stars and I saw no results on a real robot.
- [PerturbMind AI (扰动之心), AlphaCell 1.0 Pro](https://zhidx.com/p/605972.html) (company, same): Released a 1-billion-parameter model that represents a cell's state in a learned hidden space and predicts how it moves after a drug or gene change; it plans to sell subscriptions, private installs and joint drug projects, and says prototype systems are being deployed with drug developers.
- [Intellegens, Frontier AI world-model project](https://intellegens.com/world-models-the-next-materials-blockbuster/) (company, same): A UK materials software company says it is building world models, trained on real data plus physics simulation, that play out multi-step processing routes before a furnace is heated; the first case is sintering and brazing of carbide drill bits with a manufacturer and Innovate UK support, and it is a project, not a product.
- [Rivercell](https://www.rivercell.ai) (company, same): Paris startup building an automated lab and a 'world model of the cell' together, where the model will choose experiments and the lab will run them; described in the future tense, with partnerships open.
- [CellOS (Vitaura and Chinese Academy of Sciences)](https://www.biorxiv.org/content/10.64898/2026.06.18.733163v1) (paper, near): A 12-billion-parameter cell model trained on 390.5 million cells whose last training stage uses a JEPA-style objective to line up two views of a cell, and which reports better prediction of responses to gene or drug changes.
- [GrayMatter Robotics, Process World Model](https://factory.graymatter-robotics.com/world-models-for-manufacturing-processes/) (in house, near): Predicts how a part's surface will change after a candidate sanding action, pretrained in a simulator and then adjusted with a small set of real trials; it is part of the company's own robot platform and is for factory finishing, not lab work.
- [SciWorldBench](https://arxiv.org/abs/2611.20899) (paper, near): Tests ten video generation models on pairs of science experiments that differ in one condition and finds they often show the same outcome for both, so today's video models are not reliable for rehearsing experiments.

## Turned out not to match
- Rivercell: not yet a product. Its site says it is building the model and that the model 'will choose experiments', so it shows intent only.
- Intellegens: marked 'same', but the page describes a research project with Innovate UK support that is still being developed and validated. It should be 'near'.
- CellType: its YC page describes language models taught to read cell data plus AI agents that run drug discovery. It is relevant to cells but is not a learned step-by-step simulator of lab runs.
- GrayMatter Robotics: real, but it predicts sanding results inside the company's own factory robots, not lab work. The first answer said so.

## World model companies whose pages mention it
- [CellType](https://www.ycombinator.com/companies/celltype) (sells it): It says its model screened over 4,000 drugs, predicted a previously unknown effect on tumours that lab tests then confirmed, and that it works with top-10 drug companies.
- [Rivercell](https://www.rivercell.ai/manifesto) (announced only): It plans a model trained on its own lab runs that predicts how a cell's state changes over time after a treatment, including combinations and order; the page describes this as work to be done.
- [Gaowei Pharma (高维医药)](https://news.pedaily.cn/202610/570228.shtml) (announced only): It says it is building a world model that simulates how a biological network reacts when a drug target is changed, to predict whether a drug could work and its side effects; it is described as under construction.
- [Raodong Zhixin (扰动之心)](https://news.pedaily.cn/202610/571101.shtml) (does it in house): It announced AlphaCell 1.0 Pro, described as a world model that works out how a virtual cell's state changes, and says it uses the wider platform for its own target and drug discovery.

## LLM companies it came from
Discovered Materials, Infera, Petrichor, rekursiv.ai, Asteromorph, Discovery Loop, Synthetic Sciences, 10x Science
