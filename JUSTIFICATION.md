# JUSTIFICATION - which route, and why

All numbers here are from my own notebook run and are in `results.json`. Settings unless stated:
γ = 0.95, score = exact discounted return from stock 5 in the endless shop, seeds 0-9, Q-learning with
the default α = 0.5 / (1 + n/50) and ε = 0.2 (not changed), sweep with 30 episodes per level
(33,000 days), Q-learning with 100,000 days.

## 1. What was held identical

I wrote three functions. `bellman_backup` computes Q(s, a) = R(s, a) + γ · Σ P(s'|s, a) · V(s') for the
whole table with `(p_next @ v).T` and puts `-inf` on orders that do not fit. `epsilon_greedy` takes a
random fitting order with probability ε, otherwise the fitting order with the highest Q. `q_update`
moves Q(s, a) by α towards r + γ · max Q(s', ·). The shop never ends, so the update always looks
ahead, also on the last day of an episode (truncation, not termination). Everything else was given.

Both checks passed. `check_bellman_backup` tests V = 0, a constant V and an uneven V against a direct
average over demand, so it confirms I sum over the next state. `check_q_learning` tests the greedy
choice, that random choices are always legal, the share of greedy choices at ε = 0.2, and one update
done by hand. They do not test whether Q-learning learns a good policy; Parts 3-4 measure that.

All routes used the same shop, the same γ, the same scoring function and the same 10 seeds (see the
`compare_strategies` calls in Parts 3 and 4b). What was not the same is the data: VI used 0 days but
the full model, the sweep 33,000 days, Q-learning 100,000. Part 4c gives both sampling routes the same
days (only at 1,000 days the sweep used 2,200, its minimum).

## 2. Why each route behaves as it does

**Order-up-to sweep: Monte Carlo inside a limited family of policies.** It can never beat the best
order-up-to rule (bias), and with few episodes it can pick the wrong S (noise). On the lecture shop
the optimum is order-up-to-4, so the sweep found it on all seeds (regret 0.0). With a fee the best
policy becomes an (s, S) rule ("order up to 5 when stock ≤ 2" at K = 100), because every order pays
the fee, so it is better to order more and less often. The sweep cannot represent that, so its regret
stays at 352.1 however many days it gets. In Part 4a this gap grows with the fee: 54.3, 352.1, 983.3,
1,896.2, 2,864.5 for K = 50 to 400. It stops working whenever the best policy is outside its family.

**Value iteration: the Bellman backup is a γ-contraction.** Each sweep shrinks the error by at least
0.95, so V converges to V* from any start and its greedy policy is optimal. I expected a few hundred
sweeps; it took 386 (25,476 backups), with 0 days and no randomness. It stops working without a model,
with a wrong model (optimal for the wrong shop), for very large state spaces, and it slows down when
γ is close to 1.

**Q-learning: stochastic approximation of the same fixed point, from samples.** It converges if every
pair keeps being tried (ε = 0.2) and Σα = ∞, Σα² < ∞, which the 1/n-like step rule satisfies. Because
it learns the same Q* as VI, it can find the (s, S) rule, so at K = 100 it beat the sweep (regret 81.8
vs 352.1). But it is slow and noisy: sd 86.7 across seeds, worst seed 296.0. In Part 4c its regret falls
from 844.1 (1,000 days) to 136.0 (10,000) and then stops at about 81 (30,000 and 100,000 days), I think
because the last errors are on rarely visited pairs and α keeps shrinking. It stops working when days
are real (100,000 days ≈ 274 years) or when demand changes over time.

## 3. What was measured

**Lecture shop (no fee):** optimum 8,460.2. VI and the sweep both reach it (regret 0.0, sweep sd 0.0).
Q-learning: mean 8,421.0, sd 41.5, min 8,341.5, regret 39.2.

**Fee K = 100:** optimum 7,123.3. Sweep: 6,771.2 on all seeds, regret 352.1. Q-learning: mean 7,041.5,
sd 86.7, min 6,827.3, regret 81.8. VI: regret 0.

**Same days, K = 100** (regret in tenge, 10 seeds):

| days | Q-learning mean | sd | max | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|
| 1,000 | 844.1 | 339.8 | 1,330.3 | 2,200 | 370.9 | 540.3 |
| 3,000 | 330.4 | 286.2 | 905.5 | 2,200 | 370.9 | 540.3 |
| 10,000 | 136.0 | 152.5 | 490.8 | 9,900 | 370.9 | 540.3 |
| 30,000 | 81.1 | 64.5 | 233.2 | 29,700 | 352.1 | 352.1 |
| 100,000 | 81.8 | 86.7 | 296.0 | 99,000 | 352.1 | 352.1 |

**Why K = 100.** At K = 50 the order-up-to rule loses only 54.3, about Q-learning's seed spread, so it
would not separate the routes. K = 100 is the smallest fee where it clearly loses (352.1, about 5 % of
the optimum) and the best policy changes shape. It is also realistic: half of the 200-tenge unit margin.

**Why regret and same seeds.** The two shops have different optimums and scores can go negative, so
regret (optimum - score) is the only fair common measure. Same seeds mean the routes see the same
random demand, so differences come from the route, not from luck.

## 4. The choice, and what would reverse it

I recommend **value iteration** for a manager who **knows or can estimate the demand distribution**
(how often 0-6 units sell per day, which can be counted from sales records). It is exactly optimal,
beats the sweep by 352.1 and Q-learning by 81.8 at K = 100, uses 0 days and less than a second, and
adapts its policy shape when the fee changes ("up to 4 when ≤ 3" at K = 0, "up to 7 when ≤ 1" at
K = 400). For a real manager a day of experience is a real day: Q-learning needed about 10,000 days
(≈ 27 years) to reach regret 136.0, so it is only usable with a simulator, and a simulator is already
a model.

My choice would change if:
- **there is no fee and no model:** the sweep, which found the optimum on all seeds and is simple. Also
  with only about 1,000-2,200 days the sweep is safer (370.9 vs 844.1 for Q-learning at 1,000 days);
- **there is no model but a cheap simulator with 30,000+ days and a fee:** Q-learning (81.1 vs 352.1);
- **the model cannot be trusted or demand changes:** a learning route, or VI re-run on a re-estimated model;
- **the problem is much bigger:** full VI sweeps become too expensive.

## 5. What this comparison cannot settle

I tested one demand distribution, one γ, two fees and only the default ε and α, so Q-learning's
numbers may change with other settings. With 10 seeds some differences are within the spread and are
not findings: Q-learning at 30,000 vs 100,000 days (81.1 vs 81.8), Q-learning vs sweep at 3,000 days
(330.4 ± 286.2 vs 370.9), and Q-learning's regret 39.2 on the lecture shop vs its sd 41.5. What is solid:
VI is never beaten, and at K = 100 with 30,000+ days Q-learning beats the sweep. I also assumed the
model is correct and did not test VI with a wrong demand distribution, which is the biggest risk for my
recommendation. Times were measured once on one machine. Next I would run more seeds with confidence
intervals, vary ε and α, and run VI on a model estimated from 100 / 365 / 1,000 days of sales.

## 6. AI-use declaration

I used Claude (Anthropic) in a chat for this lab. It explained the task and the three routes to me.
It helped with the three functions I had to write; I typed them into the notebook myself,
compared them with the equations in the notebook and ran the checks, which passed. It also helped with
the text of `DECOMPOSITION.md` (from the README, before I opened the notebook) and of this file (from my
notebook outputs); I read and edited both and committed `DECOMPOSITION.md` first. I ran the notebook
myself in Colab and checked that every number here is in my output and in `results.json`. I can explain
the principles used here in my own words, and the responsibility for this work is mine.
