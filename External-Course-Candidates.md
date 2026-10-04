# External open-course candidates

Candidate external courses for a **supervision layer**: FlyPython links to the
course's own materials (we never copy third-party content) and adds what the
courses do not provide — a learning plan, checkpoints, `verify.py`-style
objective verification, reminders, and agent-assisted help inside the
learner's local clone.

Tracking board: <https://github.com/orgs/flypythoncom/projects/1>

## Evaluation criteria

| Criterion | What we look for |
|---|---|
| Access | Materials and assignments readable/cloneable without enrollment |
| License | Permissive license is a bonus; **no license → link only** (default copyright). Linking is always allowed |
| Verifiability | Ships tests, an autograder, or objectively checkable artifacts — the stronger the built-in grading, the less we invent |
| Audience fit | Python-centric, practical, matches "learn by building with an AI coding agent" |
| Cost | Compute/time budget a normal laptop can handle |

## Strong fit — worth building first

| Course | Why |
|---|---|
| [Stanford CS336 — Language Modeling from Scratch](https://cs336.stanford.edu/) · [code](https://github.com/stanford-cs336) | Public assignment repos with shipped pytest suites + leaderboards; build an LLM end-to-end (tokenizer → transformer → Triton kernels → SFT/GRPO). The topic this audience wants most. Watch: GPU budget needed; license unconfirmed → link only |
| [Practical Python Programming](https://github.com/dabeaz-course/practical-python) | **CC BY-SA 4.0**, ~130 exercises, pure stdlib. File-based exercises are directly checkable by `verify.py`. Zero infra cost — best **first pilot** |
| [Berkeley CS61A](https://cs61a.org/) | Ships the `ok` autograder — `python3 ok --local` grades locally with no enrollment. Open courseware. Watch: mixed Scheme/Python/SQL curriculum — scope to Python parts |

## Candidate — viable with caveats

| Course | Caveat |
|---|---|
| [CMU 10-414/714 Deep Learning Systems](https://dlsyscourse.org/) | Build mini-PyTorch (Needle); public hw0–hw4 repos. Official `mugrade` needs enrollment; wrap local tests instead. GPU for CUDA parts |
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) | Perfectly on-theme (learners build agents) but mostly self-assessed quizzes; we must add our own artifact checks |
| [Harvard CS50P](https://cs50.harvard.edu/python/) | `check50` autograder exists but runs on CS50's platform — only partially ours |
| [ETH Zurich Robot Learning 2026](https://github.com/mees-robot-learning-course/ethz-course-2026) | hw3 has an official eval harness; **no license → link only**. Niche robotics audience. Already logged in website STRATEGY |

## Watchlist — record, don't build

| Course | Reason |
|---|---|
| Berkeley CS285 (Deep RL) | Heavy compute; end-to-end RL results hard to verify objectively |
| DataTalksClub Zoomcamps | Already cohort-based with deadlines — supervision largely exists |
| Stanford CS224n | Overlaps CS336 audience; older tooling |
| MIT Missing Semester (CC BY-NC-SA) | No graded assignments — nothing to verify |
| Karpathy Zero to Hero | Videos + notebooks only, no artifacts |
| Helsinki mooc.fi Python MOOC | TMC autograder already supervises learners |
| fast.ai | Deliberately non-autograded philosophy |

## What "implementing" one looks like

Per adopted course, in this repository or alongside it:

1. A course wrapper — original learning plan + checkpoint contract
   (EN+ZH), never a copy of course materials.
2. `verify.py` that wraps the course's own grader/tests where they exist
   (CS336 pytest, CS61A `ok --local`, ETH hw3 eval) or checks our own
   original exercises where they don't.
3. Pinned upstream commit + review date, so content drift is caught.
4. No implied endorsement by the university — attribution and disclaimers
   on every page.
