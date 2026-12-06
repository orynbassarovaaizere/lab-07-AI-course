# DECOMPOSITION - the task in named parts, before any code

The task is to find an ordering policy for the shop in three different ways (order-up-to sweep,
value iteration and Q-learning), score them with the same rule, change one thing about the shop,
and then recommend one of the ways.

## 1. The subproblems

I split the task into 8 parts:

1. **S1 - Shop and scoring rule.** This part describes the shop: stock from 0 to 10, which orders
   fit on the shelf, the demand, the prices and the delivery fee K. It also gives one rule to score
   any policy: the exact discounted return from stock 5 in an endless shop with γ = 0.95. Regret is
   the optimum minus the score. This part is given.
2. **S2 - Order-up-to sweep.** It tries every rule "fill the shelf up to S" for S from 0 to 10 on
   simulated days and keeps the best S. This part is given.
3. **S3 - Value iteration.** It uses the model of the shop (P and R). I write the backup, which
   computes Q(s, a) from V. The given driver repeats it until V stops changing.
4. **S4 - Q-learning.** It has no model and learns only from days. I write the ε-greedy choice of
   the order and the update of one Q(s, a) after one day. The given driver runs the days.
5. **S5 - Fair comparison.** It runs S2, S3 and S4 on the same shop, with the same γ, the same
   scoring rule and the same 10 seeds, and makes one table with regret, spread and cost.
6. **S6 - Change one condition.** I look at several delivery fees, choose one K > 0 where the
   order-up-to rule clearly loses, and run S5 again with this K.
7. **S7 - Same number of days.** With my K, Q-learning and the sweep get the same number of days
   (from 1,000 to 100,000), so I can see how the result depends on the budget.
8. **S8 - Save and explain.** The numbers go to results.json, and I write JUSTIFICATION.md from them.

To check that nothing is missing, I went through the task sentence by sentence. "Three ways" is
S2, S3 and S4. "Score with one rule" is S1 (the rule itself) and S5 (using it the same way for
everyone). "Change one condition" is S6, and S7 is the question about days from Part 4c.
"Recommend" is S8. All three routes only need the shop, and the shop is in S1.

There is no overlap because only S1 gives scores. The routes S2-S4 only produce a policy and do not
judge it themselves. The sweep uses its simulated returns only to choose S, but its final score
still comes from S1. Only S5 puts the routes next to each other. S6 and S7 reuse S5, but each of
them changes just one thing: S6 the fee and S7 the number of days.

I could make the list shorter by joining S6 and S7 into one "experiments" part, but they change
different things and answer different questions, so I kept them separate. I also kept S1 separate
from S5, so that the scoring rule is written in one place and no route can be scored differently.

## 2. Inputs, outputs and data flow

**S1** takes the shop settings (`ShopParams`: capacity 10, price 500, unit cost 300, holding cost
40, shortage cost 100, demand probabilities for 0–6 units, start stock 5, delivery fee K) and
γ = 0.95. It gives the model `p_next` with shape (11 actions, 11 states, 11 states), the expected
`reward` (11 × 11), the `mask` (11 × 11, True when stock + order ≤ 10) and the function
`score_policy`, which returns the score of a policy in tenge.

**S2** takes the shop, γ, the number of episodes per level and a seed. It gives the best level S,
its policy and the days used (11 levels × episodes × 100 days).

**S3** takes `p_next`, `reward`, `mask` and γ. My backup takes a vector `v` of length 11 and returns
`q` of shape 11 × 11. The output is the final V, the policy, the number of sweeps and backups, and
0 days of experience.

**S4** takes the shop, γ, the number of days, a seed, ε = 0.2 and α = 0.5 with half-life 50. It
gives a Q table of shape 11 × 11 (with `-inf` for orders that do not fit), the policy and the number
of days used.

**S5** takes the three policies, the scoring rule and the seeds 0-9. It gives, for each route, the
mean, sd, min and max of the score, the mean regret, the days, the backups and the time per run.

**S6** takes the fees 0, 50, 100, 200, 300 and 400 and runs S3 for each one. It gives the gap
between the optimum and the best order-up-to rule, my chosen K, and the S5 table for that K.

**S7** takes K, the budgets of 1,000 to 100,000 days and the seeds 0-9. For each budget it gives the
regret of Q-learning (mean, sd, max) and of the sweep (mean, max, and the days it really used).

**S8** takes all of the above and gives results.json and JUSTIFICATION.md.

The data moves in this order:

1. S1 builds the shop and the scoring rule.
2. The model from S1 goes to S3. S3's policy is scored by S1, and this gives the optimum. All
   regrets are measured from it.
3. The simulator from S1 goes to S2, and the best order-up-to policy is scored by S1.
4. The simulator from S1 goes to S4, and the policy from Q is scored by S1.
5. These scores go to S5, which makes the table for the lecture shop (K = 0).
6. S5 runs again with the K from S6.
7. S2 and S4 run with equal days at this K, which is S7.
8. Everything goes to S8.

What each part does when something goes wrong:

- **S3:** if V does not settle within the allowed number of sweeps, the driver stops with an error
  and I cannot use the result as the optimum. Since γ < 1 it should always converge, so an error
  means my backup is wrong. A backup with the wrong shape, or with a non-finite value for an order
  that fits, is rejected. I run `check_bellman_backup` before S3.
- **S4:** an order that does not fit must never be chosen. Q has `-inf` there and the choice is made
  only from `mask[s]`. I run `check_q_learning` before S4.
- **S5:** no route can score above the optimum. A negative regret would mean a bug, and I would stop.
- **S6:** K has to be above 0, otherwise Part 4 is the same as Part 3.
- **S8:** if a number is not in my notebook output or in results.json, I do not use it.

Each part can be built from its description alone. For example, S3 only needs the arrays and γ, and
S4 only needs a simulator and the mask, so neither needs to know about the other.

## 3. Constraints, assumptions and the reason for the split

**Constraints:**

- All routes are scored with the same rule: exact value, endless shop, start stock 5, γ = 0.95
  (S1, S5).
- Value iteration may use the model. Q-learning may not and only sees (s, a, r, s') each day. The
  sweep can only simulate (S2, S3, S4).
- Both random routes use the same γ and the same 10 seeds (S5, S6, S7).
- An order must fit on the shelf, so stock + order ≤ 10 (S2, S3, S4).
- The end of a 100-day episode is truncation, not termination, so Q-learning still looks ahead on
  the last day (S4).
- In S7 both routes get the same days, except that the sweep needs at least 2,200 days (S7).
- Every number I report comes from my own notebook (S8).
- Only numpy, and the whole run takes about a minute (all parts).

**Assumptions:**

- Demand comes from the same fixed distribution every day, and the shop does not change over time.
  This matters for S3, because the model must be correct, and for S4, because old days must still
  be useful later.
- The state is only the stock on the shelf, and orders arrive immediately (S1, S3, S4).
- γ = 0.95 shows how much the manager values tomorrow compared with today (S1, S8).
- 10 seeds are enough to see how much a random route changes between runs (S5, S7).
- A simulated day is treated like a real day, but in a real shop each day of experience costs a real
  day (S7, S8).

**Why this split.** I split the task by what each route is allowed to know (the model, a simulator,
or only experience), and I kept the "judge" (S1) apart from the routes (S2-S4). This is the most
important point. If each route scored itself, the sweep would report a noisy simulated return,
Q-learning its own max Q and value iteration its V(5), and these numbers could not be compared.

**A split I rejected.** I thought about making one part per route that does everything ("sweep: make
a policy and score it", the same for VI and Q-learning) and then a final "compare" part. I rejected
it because the scoring would then be written three times and could differ without me noticing, for
example noise in one route, the exact value in another, or a different start stock or horizon. It
also hides that γ and the seeds must be the same, and there is no natural place for the fee and the
days experiments, which use all three routes.

**The assumption that would hurt most if it were wrong** is that the demand distribution (the model)
is known and correct. Value iteration gives the optimum that every regret is measured from. If the
real demand were different, VI would be optimal for the wrong shop, and the whole comparison would
use the wrong reference point.
