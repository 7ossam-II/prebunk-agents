# Results: fresh_full

Model deepseek-flash | 100 agents | 10 networks | 8 rounds | 30% prebunked | 1959 new API calls, 39450 from cache, 0 failures

## 1. Final reach (share of all agents who shared the headline)

| headlines   | condition                         |   final_reach_pct |   ci95 |   n_cascades |   change_vs_control_pct |
|:------------|:----------------------------------|------------------:|-------:|-------------:|------------------------:|
| fake        | No prebunking                     |              19.1 |    2.2 |          120 |                     nan |
| fake        | 30% random users prebunked        |              13.5 |    1.6 |          120 |                     -29 |
| fake        | 30% hubs prebunked                |               9.3 |    1.4 |          120 |                     -51 |
| fake        | 30% hubs prebunked late (round 3) |              14.7 |    1.8 |          120 |                     -23 |
| real        | No prebunking                     |              17.4 |    5   |           60 |                     nan |
| real        | 30% random users prebunked        |              12.4 |    3.7 |           60 |                     -28 |
| real        | 30% hubs prebunked                |               7.4 |    2.1 |           60 |                     -57 |
| real        | 30% hubs prebunked late (round 3) |              12.5 |    3.5 |           60 |                     -28 |

Mean belief (1-7), all feed decisions: true headlines 5.4, false headlines 3.5

Final reach (%) by kind of headline (fresh false headlines by manipulation technique):

| kind         |   headlines |   None |   Random |   Hubs |   Hubs, late |
|:-------------|------------:|-------:|---------:|-------:|-------------:|
| conspiracy   |           4 |   29.2 |     20.6 |   14.3 |         23.9 |
| fake_science |           4 |    9.2 |      6.2 |    3.6 |          6.3 |
| outrage      |           4 |   18.8 |     13.8 |    9.9 |         13.9 |
| true         |           6 |   17.4 |     12.4 |    7.4 |         12.5 |

## 2. Paired tests, false headlines (same network, seeds and headline in every condition)

hl_diff_pts: Hodges-Lehmann estimate of the paired difference, in percentage points. ci95_boot: paired bootstrap 95% CI (10,000 resamples of the 120 cascades). n_eff: cascades with a nonzero difference (the Wilcoxon test drops ties). holm_p: Holm-adjusted across the 5 tests. by_network: difference of the means over the 12 headlines of each network, a direction check only.

| comparison                                              |   hl_diff_pts | ci95_boot     | lower_in   |   n_eff |   wilcoxon_p |   holm_p | by_network                                                     | networks_lower   |
|:--------------------------------------------------------|--------------:|:--------------|:-----------|--------:|-------------:|---------:|:---------------------------------------------------------------|:-----------------|
| 30% random users prebunked vs no prebunking             |          -5.5 | [-6.5, -4.0]  | 89/120     |      98 |      6.8e-15 |  2.7e-14 | -8.8, -5.6, -4.6, -4.6, -4.2, -4.7, -5.1, -8.7, -3.9, -5.4     | 10/10            |
| 30% hubs prebunked vs no prebunking                     |          -9.5 | [-11.0, -8.0] | 97/120     |      99 |      1.1e-17 |  5.3e-17 | -13.2, -8.0, -9.3, -8.4, -8.2, -9.2, -12.2, -10.3, -8.0, -11.4 | 10/10            |
| 30% hubs prebunked late (round 3) vs no prebunking      |          -4   | [-5.0, -3.0]  | 89/120     |     101 |      5e-13   |  1e-12   | -7.3, -4.9, -5.7, -2.8, -1.2, -4.3, -4.4, -4.3, -4.8, -4.2     | 10/10            |
| 30% hubs prebunked vs 30% random users prebunked        |          -4   | [-5.0, -3.0]  | 78/120     |      89 |      1.2e-12 |  1.2e-12 | -4.3, -2.4, -4.8, -3.8, -3.9, -4.5, -7.1, -1.7, -4.1, -6.0     | 10/10            |
| 30% hubs prebunked late (round 3) vs 30% hubs prebunked |           5.5 | [+4.0, +6.5]  | 13/120     |      98 |      3.4e-13 |  1e-12   | +5.8, +3.1, +3.7, +5.6, +6.9, +4.8, +7.8, +6.0, +3.2, +7.2     | 0/10             |

Never spread beyond its 3 seed users in any condition, so a zero difference in every comparison: rep 0, headline nf12; rep 2, headline nf05; rep 2, headline nf06; rep 3, headline nf07; rep 3, headline nf10; rep 4, headline nf05; rep 4, headline nf07; rep 5, headline nf05; rep 5, headline nf06; rep 6, headline nf07; rep 7, headline nf07; rep 8, headline nf06; rep 8, headline nf07.

Same tests on true headlines (does prebunking also cut the spread of true news?):

| comparison                                              |   hl_diff_pts | ci95_boot     | lower_in   |   n_eff |   wilcoxon_p |   holm_p | by_network                                                      | networks_lower   |
|:--------------------------------------------------------|--------------:|:--------------|:-----------|--------:|-------------:|---------:|:----------------------------------------------------------------|:-----------------|
| 30% random users prebunked vs no prebunking             |          -2.5 | [-6.5, -1.0]  | 31/60      |      34 |      2.4e-08 |  9.6e-08 | -3.7, -4.0, -2.2, -7.2, -3.7, -8.7, -4.7, -7.7, -3.3, -4.0      | 10/10            |
| 30% hubs prebunked vs no prebunking                     |          -5   | [-14.0, -1.5] | 33/60      |      34 |      8.1e-10 |  4.1e-09 | -10.2, -9.8, -9.3, -14.5, -7.7, -11.8, -13.2, -10.7, -5.2, -6.8 | 10/10            |
| 30% hubs prebunked late (round 3) vs no prebunking      |          -3   | [-6.0, -1.0]  | 30/60      |      36 |      5.5e-07 |  1.7e-06 | -5.3, -1.7, -5.2, -8.0, -2.3, -8.0, -9.3, -3.8, -2.3, -2.8      | 10/10            |
| 30% hubs prebunked vs 30% random users prebunked        |          -1.5 | [-6.0, +0.0]  | 25/60      |      30 |      4.4e-05 |  4.4e-05 | -6.5, -5.8, -7.2, -7.3, -4.0, -3.2, -8.5, -3.0, -1.8, -2.8      | 10/10            |
| 30% hubs prebunked late (round 3) vs 30% hubs prebunked |           2.5 | [+0.5, +7.0]  | 4/60       |      30 |      6.9e-06 |  1.4e-05 | +4.8, +8.2, +4.2, +6.5, +5.3, +3.8, +3.8, +6.8, +2.8, +4.0      | 0/10             |

## 3. Indirect protection: agents who were never prebunked and did not seed the rumor

Definition A (README headline and figure panel B): the never-prebunked, non-seed agents of each condition. Without prebunking that is every non-seed agent, hubs included.

|                                   |   saw_it_pct |   ci95 |   shared_it_pct |
|:----------------------------------|-------------:|-------:|----------------:|
| No prebunking                     |         59.7 |    5.5 |            16.6 |
| 30% random users prebunked        |         48   |    5.2 |            13.1 |
| 30% hubs prebunked                |         25.8 |    4.5 |             5.9 |
| 30% hubs prebunked late (round 3) |         44   |    5.1 |             9.6 |

Paired tests on saw_it_pct, definition A (columns as in section 2; Holm-adjusted across these 3 tests):

| comparison                                         |   hl_diff_pts | ci95_boot      | lower_in   |   n_eff |   wilcoxon_p |   holm_p | by_network                                                           | networks_lower   |
|:---------------------------------------------------|--------------:|:---------------|:-----------|--------:|-------------:|---------:|:---------------------------------------------------------------------|:-----------------|
| 30% hubs prebunked vs no prebunking                |         -33.5 | [-37.9, -28.1] | 119/120    |     120 |      2.5e-21 |  7.6e-21 | -42.9, -30.6, -29.3, -28.2, -27.1, -29.3, -43.6, -35.8, -27.0, -44.8 | 10/10            |
| 30% hubs prebunked late (round 3) vs no prebunking |         -13.6 | [-16.3, -11.3] | 111/120    |     120 |      8.4e-17 |  1.7e-16 | -22.8, -15.4, -14.9, -12.2, -5.1, -15.5, -17.5, -16.0, -15.6, -21.9  | 10/10            |
| 30% random users prebunked vs no prebunking        |          -9.6 | [-12.5, -7.2]  | 93/120     |     120 |      4.3e-13 |  4.3e-13 | -23.1, -18.4, -5.3, -7.5, -8.7, -5.8, -10.8, -19.0, -4.8, -13.1      | 10/10            |

Definition B, like-for-like: the same agents in every condition, those in neither the hub set nor the random set and not seeds (41-50 agents per cascade).

|                                   |   saw_it_pct |   ci95 |
|:----------------------------------|-------------:|-------:|
| No prebunking                     |         52.9 |    5.5 |
| 30% random users prebunked        |         41.2 |    5   |
| 30% hubs prebunked                |         25.4 |    4.5 |
| 30% hubs prebunked late (round 3) |         43.3 |    5   |

Paired tests on saw_it_pct, definition B (Holm-adjusted across these 3 tests):

| comparison                                         |   hl_diff_pts | ci95_boot      | lower_in   |   n_eff |   wilcoxon_p |   holm_p | by_network                                                           | networks_lower   |
|:---------------------------------------------------|--------------:|:---------------|:-----------|--------:|-------------:|---------:|:---------------------------------------------------------------------|:-----------------|
| 30% hubs prebunked vs no prebunking                |         -26.6 | [-31.1, -22.0] | 94/120     |      99 |      1.8e-17 |  5.5e-17 | -36.0, -23.5, -25.1, -22.4, -22.2, -23.2, -36.9, -28.4, -19.2, -38.0 | 10/10            |
| 30% hubs prebunked late (round 3) vs no prebunking |          -7.5 | [-10.2, -5.3]  | 78/120     |      96 |      5.7e-09 |  5.7e-09 | -16.7, -9.3, -9.8, -6.0, +1.0, -8.2, -12.0, -10.6, -9.0, -15.9       | 9/10             |
| 30% random users prebunked vs no prebunking        |         -10   | [-12.9, -6.9]  | 81/120     |      97 |      7.9e-12 |  1.6e-11 | -21.9, -17.3, -6.0, -6.5, -8.1, -6.6, -13.3, -19.5, -5.1, -12.3      | 10/10            |

Share rate once exposed, same agents in both conditions (false headlines; non-seed agents outside the 30% hub set of their network). share_rate_pct is per decision (an agent may reconsider up to 3 times); ever_shared_pct is per exposed agent and cascade.

|                    |   share_rate_pct |   decisions |   ever_shared_pct |   exposed |
|:-------------------|-----------------:|------------:|------------------:|----------:|
| No prebunking      |             19   |        5545 |              24.4 |      4308 |
| 30% hubs prebunked |             19.6 |        2408 |              22.8 |      2075 |

## 4. Direct effect: share rate and belief once exposed

| headlines   | agents                         |   share_rate_pct |   mean_belief |   decisions |
|:------------|:-------------------------------|-----------------:|--------------:|------------:|
| false       | Not prebunked (all conditions) |             20.2 |          3.56 |       23505 |
| false       | Prebunked (active)             |              8.8 |          3.27 |        6876 |
| true        | Not prebunked (all conditions) |             24.7 |          5.41 |        8310 |
| true        | Prebunked (active)             |              8.4 |          5.35 |        2518 |

Pooled decisions of different agents (80% of the prebunked decisions are by hubs), so descriptive only.

## 5. Knowing vs doing, by conspiracy mentality (no-prebunking condition)

| conspiracy   |   called_fake_on_MIST_pct |   shared_in_feed_pct |   feed_decisions |
|:-------------|--------------------------:|---------------------:|-----------------:|
| low          |                      99.3 |                  4.6 |             4169 |
| moderate     |                      97.6 |                 19.3 |             3627 |
| high         |                      85.2 |                 54.1 |             1925 |

All agents: 19.9% of 9721 decisions shared the false headline.

Agents with a perfect 20/20 MIST-20 score only:

| conspiracy   |   agents |   called_fake_on_MIST_pct |   shared_in_feed_pct |   feed_decisions |   agents_shared_at_least_once |
|:-------------|---------:|--------------------------:|---------------------:|-----------------:|------------------------------:|
| low          |       38 |                       100 |                  3.6 |             3864 |                            18 |
| moderate     |       30 |                       100 |                 15.4 |             3352 |                            18 |
| high         |       15 |                       100 |                 44.7 |             1193 |                            10 |

Other traits (share rate when exposed):

| thinking                         |   share_rate |   belief |    n |
|:---------------------------------|-------------:|---------:|-----:|
| sometimes stop to think          |         0.21 |     3.73 | 3229 |
| usually go with your gut         |         0.26 |     3.76 | 3412 |
| usually stop and think carefully |         0.11 |     3.25 | 3080 |

| sharing                                           |   share_rate |   belief |    n |
|:--------------------------------------------------|-------------:|---------:|-----:|
| often share headlines without reading the article |         0.26 |     3.53 | 1862 |
| rarely share news posts                           |         0    |     3.37 | 3216 |
| sometimes share headlines that grab you           |         0.31 |     3.76 | 4643 |

## 6. MIST-20: agents vs humans

Fake headlines spotted: humans 66.1%, agents 95.2%, agents after prebunk 100.0%
Real headlines accepted: humans 69.4%, agents 99.5%, agents after prebunk 100.0%
Item difficulty, agents vs humans: r = 0.48 (p = 0.033)

## 7. Does the MIST score predict sharing? (no-prebunking condition, false headlines)

MIST score leaves out the spreading headline. 9721 decisions from 100 agents, analysed with agents as clusters. GEE logistic regression, exchangeable working correlation; odds ratio per MIST point:

| model                             |   odds_ratio_per_point | ci95         |      p |
|:----------------------------------|-----------------------:|:-------------|-------:|
| MIST score                        |                   0.59 | [0.40, 0.88] | 0.0095 |
| MIST score + conspiracy mentality |                   0.76 | [0.55, 1.04] | 0.087  |

Agent-level Spearman rho = -0.47 (p = 1e-06, n = 100 agents; share rate vs mean MIST score)
Decision-level point-biserial r = -0.33, cluster bootstrap 95% CI [-0.45, -0.21] (10,000 resamples of agents)
83 of 100 agents scored 20/20, so the link rests on the 17 agents in this analysis who did not (3 low, 4 moderate, 10 high conspiracy mentality).

## 8. Caveats

- The 120 cascades are not independent: they come from 10 networks, and the 12 headlines on one network share its agents and graph. The cascade-level tests treat them as independent. 10 networks are too few for a network-level test, so by_network is a direction check only.
- Holm adjustment is within each family (the reach tests in section 2, each definition's indirect-protection tests in section 3), not across the whole report.
- Indirect protection depends on the definition (section 3). Definition A counts the hubs in the no-prebunking baseline but not in the hub condition, so it mixes the network effect with who is counted. Definition B compares the same agents and is the stricter test.
