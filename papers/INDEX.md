# Riichi Mahjong AI — Paper Library

**Naming convention**: `YEAR_AuthorLastname_ShortKeyword.pdf`
**Total**: ~170 papers across 6 categories

---

## mahjong/ — Mahjong-Specific (34 papers)

Mahjong AI systems, shanten algorithms, frameworks, surveys, mahjong RL/BC.

| File | DOI / arXiv | Notes |
|------|-------------|-------|
| 2014_Wu_CompetitionFramework.pdf | 10.3233/ICG-2014-37111 | Tournament protocol, inter-program communication, scoring rules |
| 2015_Mizukami_Bakuuchi_MonteCarlo.pdf | 10.1109/cig.2015.7317929 | Monte Carlo + opponent modeling; Tenhou 1718; pre-DL SOTA |
| 2017_Sato_PlayStyleAnalysis.pdf | 10.1080/17445760.2015.1049267 | 4 behavioral patterns from Houou-table data |
| 2019_Gao_CNN_BC.pdf | arXiv:1906.02146 | 70.44% discard accuracy; new data model for imperfect-info |
| 2019_Wang_DeepResNet_4P.pdf | 10.1007/s11042-019-7682-5 | ResNet for 4P Chinese Mahjong |
| 2020_Li_Suphx.pdf | arXiv:2003.13590 | Microsoft; oracle guiding; first AI >99.99% Tenhou players |
| 2020_Zheng_Review_MahjongAI.pdf | 10.1145/3438872.3439104 | Survey: MCTS, opponent modeling, CNN/RNN, early RL |
| 2021_Kurita_MDP_Abstraction.pdf | 10.1109/TG.2020.3036471 | Formal MDP framework; basis for akochan |
| 2021_Lin_Phoenix_OracleGuiding.pdf | USC CSCI527 | Suphx-based + oracle guiding; interpretable |
| 2021_Wang_GameTreeSearch.pdf | 10.3233/ICG-210179 | Knowledge + search tree for Mahjong |
| 2022_Gao_BloodyMahjong_XGBoost.pdf | 10.1049/cit2.12031 | DenseNet + XGBoost; 83% accuracy Bloody Mahjong |
| 2022_Han_VLOG_OracleGuiding.pdf | OpenReview: pjqqxepwoMy | ICLR 2022; variational oracle guiding; basis for Kula VLOG |
| 2022_Koyamada_Mjx.pdf | 10.1109/CoG51982.2022.9893712 | 100x faster; C++/Python; Gym API; Tenhou rules |
| 2022_Li_Speedup_RVR.pdf | 10.1109/CoG51982.2022.9893584 | Global oracle as value baseline; RVR reduces RL variance |
| 2022_Wang_DeficiencyComputing.pdf | 10.1016/j.entcom.2022.100509 | 1.2M shanten configs; <1/50th sec each |
| 2022_Zhao_Meowjong_3P_DRL.pdf | 10.1109/CoG51982.2022.9893576 | First Sanma AI with DRL; 5 CNNs + Monte Carlo PG |
| 2022_Zhao_Meowjong_3P_Thesis.pdf | arXiv:2202.12847 | Full thesis version of Meowjong |
| 2023_Lu_OIM_Playground.pdf | 10.3390/a16050235 | OIM vs Riichi rules; IJCAI competition results |
| 2023_Ouyang_MCTS_DeepRL.pdf | 10.3390/electronics12112453 | AlphaZero-style MCTS for Mahjong; 3rd at 2022 Chinese tournament |
| 2023_Yan_DEDeficiency.pdf | 10.3390/math11092135 | Evolutionary algorithm for shanten |
| 2024_Li_LsAcMJ.pdf | 10.1155/2024/4558614 | LSTM-based A2C + experience replay; two-stage training |
| 2024_Li_Tjong_Transformer.pdf | 10.1049/cit2.12298 | 15M params; type→tile hierarchy; top 1% Botzone |
| 2024_Liu_AI_Mahjong_Survey.pdf | 10.61173/e722kc17 | Reviews Suphx, Tjong, Kanachan, ZJU models |
| 2024_Lu_IJCAI_Competition.pdf | 10.24963/ijcai.2024/1020 | IJCAI 2024; 3 competition years |
| 2024_Yan_BranchBound.pdf | 10.1007/s00500-023-09437-6 | Octree + B&B pruning for shanten |
| 2024_Yan_FastShanten.pdf | 10.23919/cje.2022.00.259 | ~100x faster shanten; core for Kula |
| 2025_Li_DPPO_ResMJ.pdf | 10.1016/j.engappai.2025.113475 | Res2Net + LSTM; Chinese Standard Mahjong |
| 2025_Li_Mxplainer.pdf | 10.3390/a18120738 | Parameterized search → NN; 92%+ top-3; XAI for Mahjong |
| 2025_Li_StylePPO.pdf | arXiv:2506.16995 | MPPO: RL preserving BC-trained style diversity; champion-level |
| 2025_Licato_EvoSparrow.pdf | 10.1609/aiide.v21i1.36833 | CMA-ES evolution for Sparrow Mahjong |
| 2025_Sha_EnduringAppeal.pdf | 10.1016/j.entcom.2024.100915 | Game Refinement Theory; GR~0.088 humans vs ~0.076 AI |
| 2025_Tang_SDW_Evaluation.pdf | ICAART 2025 | Stable Draw Wall; reduces variance in strength assessment |
| 2025_Wang_LLM_CardGames.pdf | arXiv:2509.01328 | LLMs competitive with specialized RL after SFT |
| _UNKNOWN_AIP_5.0307757.pdf | 10.1063/5.0307757 | **[UNIDENTIFIED]** AIP Conference Proceedings |

---

## architecture/ — Neural Network Architectures (23 papers)

Transformer, SSM, attention mechanisms — building blocks for Kula's trunk.

| File | arXiv | Kula relevance |
|------|-------|----------------|
| 2016_Ba_LayerNorm.pdf | arXiv:1607.06450 | Layer normalization; RMSNorm variant in Kula |
| 2017_Jang_GumbelSoftmax.pdf | arXiv:1611.01144 | Gumbel-Softmax STE; HierarchicalActionHead |
| 2017_Vaswani_AttentionIsAllYouNeed.pdf | arXiv:1706.03762 | Transformer; MHA, FFN, positional encoding |
| 2018_Perez_FiLM.pdf | arXiv:1709.07871 | **FiLM**; AllTypeFiLM action head |
| 2019_Shazeer_MQA.pdf | arXiv:1911.02150 | Multi-Query Attention; GQA generalization |
| 2019_Zhang_RMSNorm.pdf | arXiv:1910.07467 | RMSNorm; pre-norm in trunk |
| 2020_Shazeer_SwiGLU.pdf | arXiv:2002.05202 | **SwiGLU**; FFN activation (d_ff=2816) |
| 2021_Fedus_SwitchTransformers.pdf | arXiv:2101.03961 | Switch Transformers; MoE routing reference |
| 2021_Su_RoPE.pdf | arXiv:2104.09864 | **RoPE**; rotary position encoding |
| 2022_Hoffmann_Chinchilla.pdf | arXiv:2203.15556 | **Chinchilla scaling**; parameter allocation |
| 2022_Press_ALiBi.pdf | arXiv:2108.12409 | ALiBi; alternative to RoPE |
| 2022_Reed_Gato.pdf | arXiv:2205.06175 | Gato; multi-task + hierarchical action |
| 2022_Zoph_STMoE.pdf | arXiv:2202.08906 | ST-MoE; z-loss + load balance |
| 2023_Ainslie_GQA.pdf | arXiv:2305.13245 | **GQA**; 8Q/4KV in Kula |
| 2023_Dao_FlashAttention2.pdf | arXiv:2307.08691 | **FlashAttention-2**; memory-efficient |
| 2023_Gu_Mamba.pdf | arXiv:2312.00752 | **Mamba**; selective SSM; belief corrector option |
| 2023_Orvieto_LRU.pdf | arXiv:2303.06349 | **LRU**; direct basis for FVBE corrector |
| 2023_Puigcerver_SoftMoE.pdf | arXiv:2308.00951 | Soft MoE; differentiable routing |
| 2023_Touvron_LLaMA.pdf | arXiv:2302.13971 | **LLaMA**; Kula trunk blueprint |
| 2024_Dao_Mamba2.pdf | arXiv:2405.21060 | **Mamba-2 SSD**; future hybrid trunk |
| 2024_DeLuca_Griffin.pdf | arXiv:2402.19427 | **Griffin**; RNN+attention hybrid |
| 2024_Lieber_Jamba.pdf | arXiv:2403.19887 | **Jamba**; Mamba-Transformer hybrid |
| 2026_Fahim_DepthDelusion.pdf | arXiv:2402.15758 | **Depth Delusion**; D_crit ~ d^0.44 |

---

## game_theory/ — Imperfect Information Game Theory & Solving (33 papers)

CFR, Nash, POMDP foundations, landmark game AI systems.

| File | arXiv / DOI | Notes |
|------|-------------|-------|
| 1998_Kaelbling_POMDP.pdf | arXiv:cs/9605103 | **POMDP survey**; belief sufficiency theorem |
| 2000_Hauskrecht_ValuePOMDP.pdf | — | Value function methods for POMDPs |
| 2000_Tishby_InformationBottleneck.pdf | arXiv:physics/0004057 | **Information Bottleneck**; VAE design in FVBE |
| 2007_Zinkevich_CFR.pdf | NIPS 2007 | **CFR**; regret minimization foundation |
| 2009_Daskalakis_NashPPAD.pdf | arXiv:0903.3503 | Nash PPAD-completeness for n≥3 |
| 2009_Lanctot_MCCFR.pdf | NIPS 2009 | MCCFR; sample-based CFR |
| 2011_Ross_BAPOMDP.pdf | NIPS 2007 | BA-POMDP; joint belief over state + model |
| 2012_Cowling_ISMCTS.pdf | IEEE TCIAIG 4(2) | IS-MCTS; information set search |
| 2013_Nayyar_CommonInfo.pdf | — | Common information approach to decentralized control |
| 2015_Heinrich_FSP.pdf | — | Fictitious Self-Play |
| 2016_Heinrich_NFSP.pdf | — | Neural Fictitious Self-Play |
| 2016_Kulkarni_hDQN.pdf | arXiv:1604.06057 | hDQN; hierarchical deep RL |
| 2016_Silver_AlphaGo.pdf | — | AlphaGo; MCTS + deep NN |
| 2017_Bacon_OptionCritic.pdf | arXiv:1609.05140 | Option-Critic; temporally extended actions |
| 2017_Brown_Libratus.pdf | Science 359 | **Libratus**; nested subgame solving |
| 2017_Lanctot_PSRO.pdf | — | PSRO; population-based training |
| 2017_Moravcik_DeepStack.pdf | arXiv:1701.01724 | DeepStack; continual re-solving |
| 2018_Albrecht_OpponentModeling.pdf | arXiv:1709.08071 | Opponent modeling survey |
| 2018_Foerster_LOLA.pdf | arXiv:1709.04326 | LOLA; opponent-aware learning |
| 2018_Rabinowitz_MachineToM.pdf | arXiv:1802.07740 | Machine Theory of Mind |
| 2018_Silver_AlphaZero.pdf | arXiv:1712.01815 | **AlphaZero**; MCTS + NN self-play |
| 2019_Brown_DeepCFR.pdf | — | Deep CFR; neural network CFR |
| 2019_Brown_Pluribus.pdf | arXiv:1911.07559 | **Pluribus**; superhuman 6-player poker |
| 2019_Lanctot_OpenSpiel.pdf | arXiv:1908.09453 | OpenSpiel; multi-game RL framework |
| 2019_Omidshafiei_NeuralReplicator.pdf | — | Neural Replicator Dynamics |
| 2019_Vinyals_AlphaStar.pdf | Nature 575 | AlphaStar; large-scale multi-agent self-play |
| 2020_Bard_Hanabi.pdf | — | Hanabi challenge; cooperative imperfect info |
| 2020_Brown_ReBeL.pdf | arXiv:2007.13544 | **ReBeL**; belief-state search + DRL |
| 2022_Dinh_SampledBR.pdf | — | Sampled best response |
| 2022_Perolat_DeepNash.pdf | arXiv:2206.15378 | **DeepNash**; R-NaD anti-cycling |
| 2022_Yu_MAPPO.pdf | arXiv:2103.01955 | MAPPO; centralized train / decentralized exec |
| 2024_Liu_MultiagentSearch.pdf | — | Multi-agent search in imperfect info |
| 2024_Lu_TransformersPOMDP.pdf | arXiv:2311.07504 | Transformers TC⁰; can't do iterative belief updates |

---

## opponents/ — Opponent Modeling & Belief Inference (29 papers)

Bayesian opponent modeling, belief tracking, meta-adaptation, theory of mind.

| File | arXiv / DOI | Notes |
|------|-------------|-------|
| 2002_Duff_BAMDP_Thesis.pdf | UMass PhD | **BA-MDP**; posterior over unknown parameters |
| 2004_McCracken_SafeAgentModeling.pdf | AAAI 2004 | Safe agent modeling; safety floor |
| 2005_Gmytrasiewicz_IPOMDP.pdf | arXiv:1109.2135 | **I-POMDPs**; recursive multi-agent belief |
| 2005_Southey_BayesBluff.pdf | arXiv:1207.1411 | Dirichlet priors over opponent actions |
| 2007_Ross_BAPOMDP.pdf | NIPS 2007 | BA-POMDP; partial observability extension |
| 2009_Doucet_ParticleFiltering.pdf | — | Particle filtering tutorial |
| 2009_Johanson_DataBiasedRobust.pdf | AISTATS 2009 | Nash ↔ best response interpolation |
| 2010_Silver_POMCP.pdf | NeurIPS 2010 | **POMCP**; particle belief + UCT |
| 2011_Ganzfried_GameTheoreticOppModel.pdf | AAMAS 2011 | Game-theoretic opponent modeling |
| 2015_Ganzfried_SafeExploitation.pdf | ACM TEAC 3(2) | When to deviate from equilibrium |
| 2015_Nair_ParticleBelief.pdf | — | Particle belief representations |
| 2016_He_OpponentModeling.pdf | arXiv:1609.05559 | Deep RL + MoE for opponent modeling |
| 2016_He_OpponentModelingDeepRL.pdf | arXiv:1609.05559 | (duplicate entry) |
| 2017_Finn_MAML.pdf | — | **MAML**; model-agnostic meta-learning |
| 2017_HernandezLeal_NonStationaritySurvey.pdf | arXiv:1707.09183 | Non-stationarity 5-level taxonomy |
| 2018_AlShedivat_MetaCompetitive.pdf | — | Meta-learning in competitive games |
| 2018_Raileanu_OpponentModeling.pdf | — | Opponent modeling via policy reconstruction |
| 2020_Zintgraf_VariBAD.pdf | arXiv:1910.08348 | **VariBAD**; VAE meta-learns approximate posterior |
| 2022_Bakhtin_Cicero.pdf | — | **Cicero**; Diplomacy AI; language + planning |
| 2023_Lim_ParticleBelief.pdf | — | Particle belief for large POMDPs |
| 2023_Wang_LatentWorldModel.pdf | — | Latent world models for belief |
| 2024_Ganzfried_MultiplayerOppModel.pdf | arXiv:2212.06027 | Multiplayer opponent modeling; >2 players |
| 2024_Ge_SafeRobustExploitation.pdf | PMLR 235 | OX-Search with hard safety constraints |
| 2024_Luo_OnlineBelief.pdf | — | Online belief updating |
| 2024_Notin_AutoregressiveBelief.pdf | — | Autoregressive belief estimation |
| 2024_Zhang_BayesianCFR.pdf | arXiv:2405.14122 | Bayesian-CFR; kernel-density posteriors |
| 2024_Zhao_PosteriorSampling.pdf | — | Posterior sampling for opponent adaptation |
| 2025_Ganzfried_ConsistentOppModel.pdf | arXiv:2508.17671 | Fixes convergence flaw in opponent modeling |
| 2025_Li_GenBR.pdf | arXiv:2302.00797 | **GenBR**; generative model + MCTS for Bayesian opponent prediction |

---

## search/ — Search, Planning & Test-Time Compute (29 papers)

MCTS, subgame solving, test-time compute scaling.

| File | arXiv / DOI | Notes |
|------|-------------|-------|
| 2010_Long_PIMC.pdf | — | Perfect Information Monte Carlo |
| 2010_Silver_POMCP.pdf | NeurIPS 2010 | **POMCP**; particle belief + UCT |
| 2012_Browne_MCTSSurvey.pdf | — | MCTS survey |
| 2012_Saffidine_MultiagentMCTS.pdf | — | Multi-agent MCTS |
| 2013_Furtak_RecursiveMCTS.pdf | — | Recursive MCTS for imperfect info |
| 2013_Somani_DESPOT.pdf | — | **DESPOT**; online POMDP planning |
| 2015_Lisy_OnlineMCCFR.pdf | — | Online MCCFR |
| 2015_Lisy_SmoothUCT.pdf | — | Smooth UCT for imperfect info |
| 2017_Brown_LibratusSearch.pdf | — | Libratus search component |
| 2017_Brown_SafeSubgame.pdf | — | Safe subgame solving |
| 2018_Brown_DepthLimited.pdf | — | Depth-limited solving |
| 2019_Serrino_LearnSearch.pdf | — | Learning to search |
| 2020_Brown_ReBeL_Science.pdf | — | ReBeL Science paper |
| 2020_Grill_MCTSRegularized.pdf | — | Regularized MCTS |
| 2020_Schrittwieser_MuZero.pdf | — | **MuZero**; learned model + MCTS |
| 2020_Steinberger_DREAM.pdf | — | DREAM; deep regret minimization |
| 2020_Sunberg_POMCPOW.pdf | — | POMCPOW; continuous observation POMCP |
| 2021_Morrill_ExItMCTS.pdf | — | Expert Iteration + MCTS |
| 2021_Schmid_PlayerOfGames.pdf | — | **Player of Games**; unified game-playing |
| 2021_Ye_EfficientZero.pdf | — | **EfficientZero**; sample-efficient MuZero |
| 2022_Anthony_ThinkingFastSlow.pdf | — | Fast/slow thinking in game AI |
| 2022_Danihelka_GumbelMuZero.pdf | — | Gumbel MuZero; policy improvement |
| 2022_Kovarik_SoundSearch.pdf | — | Sound search in imperfect info |
| 2023_Schmid_PolicyImprovement.pdf | — | Policy improvement via search |
| 2023_Schmid_StudentOfGames.pdf | — | **Student of Games**; unified search + learning |
| 2023_Sokota_SearchImperfect.pdf | — | Search in imperfect info games |
| 2024_Jacob_ConsensusBeam.pdf | — | Consensus beam search |
| 2024_Snell_ScalingTestTime.pdf | — | Scaling test-time compute |
| 2024_Zelikman_QuietSTaR.pdf | — | Quiet-STaR; internal reasoning |

---

## rl/ — General RL & Imitation Learning (22 papers)

Training algorithms for Kula's BC → PPO+GAE pipeline.

| File | arXiv / DOI | Kula relevance |
|------|-------------|----------------|
| 1999_Ng_PBRS_RewardShaping.pdf | ICML 1999 | PBRS theorem; reward shaping foundation |
| 2000_Sutton_PolicyGradient.pdf | NeurIPS 1999 | **Policy Gradient Theorem** |
| 2010_Ross_ReductionImitation.pdf | arXiv:1011.0686 | BC compounding error O(T²ε) |
| 2011_Ross_DAgger.pdf | AISTATS 2011 | DAgger; covariate shift fix |
| 2015_Bengio_ScheduledSampling.pdf | arXiv:1506.03099 | Scheduled sampling |
| 2015_Hinton_KnowledgeDistill.pdf | arXiv:1503.02531 | Knowledge distillation |
| 2016_Ho_GAIL.pdf | arXiv:1606.03476 | GAIL; occupancy-measure imitation |
| 2016_Schaul_PrioritizedReplay.pdf | arXiv:1511.05952 | Prioritized replay |
| 2016_Wang_DuelingDQN.pdf | arXiv:1511.06581 | Dueling V+A; ValueHead basis |
| 2017_Bellemare_C51.pdf | arXiv:1707.06887 | Distributional RL (C51) |
| 2017_Dabney_QR_DQN.pdf | arXiv:1710.10044 | QR-DQN; quantile regression |
| 2017_Guo_Calibration.pdf | arXiv:1706.04599 | Temperature scaling; ConfidenceHead |
| 2017_Schulman_PPO.pdf | arXiv:1707.06347 | **PPO**; Phase 2 core algorithm |
| 2018_Dabney_IQN.pdf | arXiv:1806.06923 | **IQN**; implicit quantile networks |
| 2018_Schulman_GAE.pdf | arXiv:1506.02438 | **GAE**; λ=0.95 temporal credit |
| 2019_Peng_AWR.pdf | arXiv:1910.00177 | AWR; advantage-weighted regression |
| 2020_Kumar_CQL.pdf | arXiv:2006.04779 | CQL; conservative offline RL |
| 2021_Chen_DecisionTransformer.pdf | arXiv:2106.01345 | Decision Transformer; rejected (§0.4) |
| 2021_Fujimoto_TD3BC.pdf | arXiv:2106.06860 | TD3+BC; minimalist offline RL |
| 2021_Kostrikov_IQL.pdf | arXiv:2110.06169 | IQL; expectile regression |
| 2023_Nakamoto_CalQL.pdf | arXiv:2303.05479 | Cal-QL; Q-value calibration |
| 2024_DeepSeek_GRPO.pdf | arXiv:2402.03300 | GRPO; rejected for Kula (§0.4) |

---

## Notable Systems Without Published Papers

| System | Author | Architecture | Status |
|--------|--------|-------------|--------|
| **Mortal** | Equim-chan | Transformer + offline+online RL (Rust) | Open-source; strongest known open Riichi AI |
| **Kanachan** | Cryolite9 | Q-learning + MCTS; 65M rounds Mahjong Soul | Open-source; targets Suphx/NAGA level |
| **akochan** | critter-mj | Multiple MDPs + efficient search | Open-source; interpretable |
| **NAGA** | DMV/DLV | 4 CNNs (discard/call/riichi/kan) | Commercial; 8-dan Tenhou |

---

Last updated: 2026-02-27 — **~170 papers** across 6 categories
