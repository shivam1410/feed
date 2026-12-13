---
title: "MobileRUA: An Agent Framework for Household Mobile Manipulation"
category: "Robotics & Engineering"
source: "HF Trending Papers"
url: "https://huggingface.co/papers/2612.14377"
authors: ["Zetian Song", "Yijin Wang", "Qize Yu", "Yue Chen", "Minghua He", "Wenxuan Song", "Hongming Chen", "Yan Qin", "Lianrui Fan", "Haocheng Tang", "Lihui Niu", "Shiyu Huang", "Haoang Li", "Ping Luo", "Jiaqi Zhang", "Siwei Ma", "Wen Gao"]
date: "2026-12-08T19:00:00.000Z"
score: 55
guid: "2612.14377"
image: "https://cdn-thumbnails.huggingface.co/social-thumbnails/papers/2612.14377.png"
generated: "2026-12-12T22:39:48+05:30"
---

Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects single-arm reachability masks onto the head view for stance and arm choice, builds a truncated signed distance field (TSDF) map online via simultaneous localization and mapping (SLAM), and pairs goal-level and motion-level primitives to reduce queries while preserving low-level control. Without per-task training or routing, MobileRUA (GPT-6.2-sol) achieves a 0.5485 Q-score and 42.00% success rate on 100 BEHAVIOR-1K tasks, exceeding RoboHarness V2 (0.4572, 26.00%), and reaches a 70.5 five-dimension average on 37 RobotAgentBench tasks, surpassing Codex / Astra 6.2 (62.3).
