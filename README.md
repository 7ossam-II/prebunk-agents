# Prebunking in LLM Agent Social Networks

**Question.** In a social network of LLM agents, can psychological inoculation ("prebunking") stop a false headline from spreading, and does it matter *who* is prebunked and *when*?

**Why it matters.** LLM agent simulations (OASIS, MiroFish, POSIM) now reproduce how rumors spread online and are starting to be used to test interventions such as fact-checks, accuracy prompts and debunking. Prebunking is psychology's best-supported defense against misinformation in humans. Rule-based network models (Pilditch, Roozenbeek, Madsen & van der Linden, 2022) predict herd-immunity effects when the right users are inoculated before beliefs consolidate, and RumorSphere (Liu et al., 2025) reports that pre-bunking flattens the rumor curve in a hybrid simulation where most agents follow fixed rules. Neither tests *who* should be prebunked, *when*, and whether never-prebunked agents are protected, with agents that all read the actual message. This project does.

## Related work

- **Gao Mengjiao & Wu Shufang (2026)**, 基于靶向人群干预的网络谣言传播控制及智能体仿真研究, *图书情报工作* (online first 2026-09-15): C-SINCR model plus 40 GPT-4 agents, with interventions targeted at user types. We target psychological inoculation by network position and timing, with matched replications, and measure protection of never-prebunked agents.
- **Li, Xu, Zhang & Malthouse (2024)**, LLM-driven multi-agent simulation for news diffusion under different network structures, arXiv:2410.13909: blocks influential agents and announces accuracy; no inoculation.
- **Liu et al. (2025)**, RumorSphere, arXiv:2509.02172: hybrid LLM and rule-based agents; pre-bunking flattens the rumor curve; no targeting, coverage or indirect-protection analysis. Here every agent is an LLM reading the message.
- **Ma Yanfang, Liu Danyang, Li Zhen & Li Zongmin (2025)**, SEICR rumor model with bidirectional spreader conversion, *系统科学与数学*: equation-based, no agents reading the message.
- **Han Jiayan & Cao Lianying (2026)**, SICMR model with official debunking, *海南师范大学学报(自然科学版)* 39(2): equation-based, and tests debunking rather than prebunking.
- **Zhou Xiaoli (2025)**, Zhengzhou University master's thesis: rule-based agent model with intentional rumor spreaders and debunking timing; we vary prebunking timing with LLM agents.
- **Pilditch et al. (2022)** and **Yang & Cao (2025)**: herd immunity with rule-based agents; we test whether the same indirect protection appears when agents are LLMs.

## Results (main run: DeepSeek `deepseek-flash`, 100 agents, 10 networks, 18 fresh headlines)

![Main run results](figures/fresh_full_overview.png)

Every condition ran on the same 120 false-headline cascades (10 networks x 12 headlines, same seed users), so conditions are compared pairwise. The headlines were written or published in October 2026, so the model cannot have seen them (`pilot/headlines.py`). Effects are Hodges-Lehmann estimates of the paired difference with a paired bootstrap 95% CI (10,000 resamples). p values are Wilcoxon signed-rank, Holm-adjusted across the five reach tests and, separately, across the three indirect-protection tests of each definition. "All 10 networks" means the difference points the same way when the headlines are averaged within each network.

| Finding | Evidence |
|---|---|
| Prebunking the 30% best-connected agents before the rumor appeared cut its reach from **19% to 9%** of agents (-51%) | -9.5 points, 95% CI [-11.0, -8.0], lower in 97/120 cascades and in all 10 networks, Holm p < .001 |
| Prebunking 30% random agents cut reach to 13.5% (-29%) | -5.5 points [-6.5, -4.0], lower in 89/120, all 10 networks, Holm p < .001 |
| **Who matters:** hubs beat random users | -4.0 points [-5.0, -3.0], lower in 78/120, all 10 networks, Holm p < .001 |
| **When matters:** prebunking the same hubs from round 3, after the rumor started, cut reach only to 15% | late minus early +5.5 points [+4.0, +6.5], late lower in only 13/120, early better in all 10 networks, Holm p < .001 |
| **Indirect protection:** agents who were never prebunked saw the rumor far less often (60% without prebunking vs 26% with hubs prebunked) | -33.5 points [-37.9, -28.1], lower in 119/120, all 10 networks, Holm p < .001. These headline numbers count all never-prebunked, non-seed agents, so the no-prebunking baseline includes the hubs. Counting only the same agents in every condition (outside both the hub and the random set) is stricter: 53% vs 25%, -26.6 points [-31.1, -22.0], all 10 networks, Holm p < .001; random users -10.0 points [-12.9, -6.9]; late hubs -7.5 points [-10.2, -5.3], 9 of 10 networks. Once exposed, the same agents (non-seed, outside the hub set) shared at the same rate in both conditions (19.0% vs 19.6% of decisions), so the protection came from the rumor not reaching them |
| **The cost: true news slows down too.** The true headlines reached 17% of agents without prebunking and 7% with hubs prebunked (-57%, against -51% for false headlines) | -5.0 points [-14.0, -1.5], all 10 networks, Holm p < .001. Prebunked agents still believed true headlines (5.35 vs 5.41 on a 7-point scale) but shared them far less (8.4% vs 24.7% of decisions); for false headlines, belief dropped a little (3.27 vs 3.56) and sharing dropped to 8.8% from 20.2%. Descriptive only: these pool decisions from different agents, and 80% of the prebunked decisions are by hubs. This prebunk mainly makes agents share less, not tell true from false better |
| **Knowing is not doing:** agents with high conspiracy mentality who scored a perfect 20/20 on the MIST still shared the false headline 44.7% of the time once exposed (low conspiracy mentality, also 20/20: 3.6%) | 15 agents, 1,193 decisions; 10 of 15 shared at least once. Higher MIST scores predict less sharing (OR 0.59 per point [0.40, 0.88], p = .0095, GEE logistic, agent clusters), but not once conspiracy mentality is in the model (OR 0.76, p = .087). 83 of 100 agents scored 20/20 |
| Manipulation techniques spread differently | Without prebunking, conspiracy framing reached 29% of agents, us-versus-them outrage 19%, fake science 9%. Prebunking the hubs roughly halved each. 13 of 120 cascades never spread beyond their seed users, 11 of them fake-science headlines |

Full tables: [`results/fresh_full/summary.md`](results/fresh_full/summary.md).

### Pilot (first run)

The pilot used three MIST-20 false headlines the model has probably seen, on 3 networks (9 cascades): [`results/pilot/summary.md`](results/pilot/summary.md), figure [`figures/pilot_overview.png`](figures/pilot_overview.png). It found the same pattern. Prebunking the hubs cut reach from 22% to 9% (-12.5 points [-20.0, -7.0], Holm p = .039), late prebunking helped less, and never-prebunked agents saw the rumor less often (70% vs 29%). With 9 cascades, random prebunking (Holm p = .078) and hubs vs random (p = .062) did not reach significance; both are clear in the main run, so those pilot results were too little data, not null effects. The pilot's true headlines barely spread (3-4%), so it could not test the cost to true news.

## What did not work, and what it means

- **Out of the box, agents almost never spread misinformation.** In a first smoke test agents shared the false headline 7% of the time and it died after the seed users. Adding three news-psychology traits to the personas (conspiracy mentality, intuitive vs analytic thinking, sharing without reading) fixed this: in the no-prebunking condition agents shared the false headline in 20% of decisions in both runs, with the gradient human studies predict (main run: low 4.6%, moderate 19.3%, high 54.1% conspiracy mentality). The traits were added once, after that smoke test, and are reported as part of the method.
- **The MIST-20 is at ceiling for LLM agents:** 95% of fakes spotted and 99.5% of real headlines accepted (main run; pilot 96% and 100%), against 66% and 69% for 1,516 U.S. adults (YouGov, 2023). The items have been public since 2023 and are likely in training data. LLM-based social simulations therefore risk underestimating misinformation spread unless agents are calibrated against human data.
- **The prebunk works by making agents share less, not by sharpening their judgment.** True news paid the same price as false news (above). The prebunk text ends with general advice to slow down before sharing; a version that teaches only the manipulation techniques is the next test.

## Design

| Part | Choice |
|---|---|
| Agents | 100 U.S. social media users: age, education, occupation, politics, media trust, Big Five, plus conspiracy mentality, intuitive vs analytic thinking, and sharing habit |
| Network | Scale-free network with clustering (Holme-Kim, m = 3, p = 0.3), so hubs exist; 10 different networks (pilot: 3) |
| Headlines | Main run: 12 new false headlines, 4 per manipulation technique, and 6 real headlines from Pew and Gallup surveys published in October 2026 (`pilot/headlines.py`). Pilot: MIST-20 items, false A, C, F and true K, M, O. Each spreads separately from 3 non-hub seed users |
| Spread rule | Each round, an agent whose friends newly shared the headline rates its accuracy (1-7) and decides whether to share; it may reconsider up to 3 times as more friends share; 8 rounds |
| Conditions | No prebunking · 30% random users prebunked · 30% hubs prebunked · 30% hubs prebunked late (from round 3) |
| Prebunk | Technique-based inoculation (conspiracy framing, fake science, us-versus-them outrage): forewarning plus a weakened example of each, none repeating a MIST claim |
| Measures | Final reach; exposure and sharing of never-prebunked agents; share rate and belief once exposed, for false and true headlines; MIST-20 taken plain and after the prebunk, compared with YouGov human data |

## Run it

Windows: `python -m venv .venv`, `.venv\Scripts\activate`, `set LLM_API_KEY=sk-...`
Mac/Linux: `python3 -m venv .venv && source .venv/bin/activate`, `export LLM_API_KEY="sk-..."`

```
pip install -r requirements.txt
python run_pilot.py --backend mock --run mock_test        # free pipeline test, fake numbers
python run_pilot.py --backend openai --run calib --calibrate   # MIST-20 only: agents vs humans
python run_pilot.py --backend openai --run pilot          # pilot (~3,000 calls, a few minutes)
python run_pilot.py --backend openai --run fresh_full --items fresh --reps 10   # main run (~41,000 calls)
python analyze.py --run fresh_full                        # figure + summary
```

The script checks the key and model before spending anything, runs DeepSeek in non-thinking mode, and caches every call so interrupted runs resume for free. Other providers: `--base-url` and `--model` (any OpenAI-compatible API).

## Limits

One model, 100 agents, one prebunk text, English only. The 120 cascades are not independent: the 12 headlines on each network share its agents and graph, and the cascade-level tests treat them as if they were independent; 10 networks are too few for a network-level test, so the per-network check is a direction check only. The true headlines are survey headlines and are not matched in style to the false ones. The prebunk sits in the prebunked agents' instructions, so their own lower sharing is partly instruction following; the indirect protection of never-prebunked agents is a network effect and does not have that problem. Agent behavior is simulated, so results describe LLM agent societies; how closely they track people is measured, not assumed.

## Next steps for the thesis

Vary prebunk coverage from 0% to 50% to locate the threshold at which spread stops; repeat the main run with a second model (Qwen, GLM, Llama); test a prebunk that teaches only the manipulation techniques, without the general advice to slow down, and true headlines matched in style to the false ones, to see whether prebunking can cut false news without slowing true news; move to OASIS to check the effects with a recommendation feed and larger networks; use Chinese Weibo rumors; compare the LLM-agent results with the predictions of rule-based inoculation models.

## Sources

- Maertens et al., The Misinformation Susceptibility Test (MIST), *Behavior Research Methods*.
- YouGov, Misinformation Susceptibility poll, April 3-9, 2023, 1,516 U.S. adult citizens.
- Pilditch, Roozenbeek, Madsen & van der Linden (2022), Psychological inoculation can reduce susceptibility to misinformation in large rational agent networks, *Royal Society Open Science*.
- Vosoughi, Roy & Aral (2018), The spread of true and false news online, *Science*.
- OASIS: Open Agent Social Interaction Simulations with One Million Agents (CAMEL-AI, 2024), arXiv:2411.11581.
- Liu et al. (2025), RumorSphere: A Framework for Million-scale Agent-based Dynamic Simulation of Rumor Propagation, arXiv:2509.02172.
- Liu et al. (2024), From Skepticism to Acceptance: Simulating the Attitude Dynamics Toward Fake News, IJCAI 2024 (debunking timing with LLM agents).
- Persona traits: Bruder et al. (2013) conspiracy mentality; Pennycook & Rand (2019) analytic thinking and misinformation; Gabielkov et al. (2016) sharing without reading.
