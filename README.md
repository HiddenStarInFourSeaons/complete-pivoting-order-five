# The exact growth factor of Gaussian elimination with complete pivoting in order five

**Li Gonglin · Public review manuscript, v0.1 (2 December 2026)**

[Read the paper (PDF)](https://github.com/HiddenStarInFourSeaons/complete-pivoting-order-five/releases/download/v0.1/pivot5-growth-v0.1.pdf) · [Download the review bundle (ZIP)](https://github.com/HiddenStarInFourSeaons/complete-pivoting-order-five/releases/download/v0.1/pivot5-review-v0.1.zip) · [Version notes](https://github.com/HiddenStarInFourSeaons/complete-pivoting-order-five/releases/tag/v0.1)

The manuscript gives a computer-assisted proof that the largest attainable growth factor over real 5-by-5 matrices and all legal complete-pivoting choices is the unique root in [4,5] of the degree-61 polynomial proposed by [Chen, Edelman and Urschel](https://arxiv.org/abs/2602.20390v2). The value lies strictly between 4.132517078632472854223346853 and 4.132517078632472854223346854.

## Reproduce the arithmetic check

Extract the review bundle, enter its `pivot5-review` directory, and run:

~~~sh
python3 -B proof/verify_all.py --jobs 8
~~~

The check uses Python 3.10+ and a C++17 compiler supporting signed 128-bit integers. It needs neither a numerical optimizer nor network access. It reconstructs 35 starting regions and verifies 1,366,660 ordinary leaves using exact arithmetic. The bundle includes the database, source, mathematical derivation, and replay log.

**Review status.** Independent review is welcome. The arithmetic replay is complete; the end-to-end Lean proof of the [Left to Solve target](https://lefttosolve.com/p/arxiv-2602.20390) is still in progress. The supplied Lean sources and audits identify exactly which results have been kernel-checked. This release is not a site-accepted Lean solution.

The author’s affiliations and correspondence address appear on the manuscript. OpenAI Codex assisted with the derivation, software, and manuscript preparation.
