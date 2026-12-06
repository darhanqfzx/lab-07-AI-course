# JUSTIFICATION — which route, and why

## 1. What was held identical

I filled in `bellman_backup`, `epsilon_greedy` and `q_update`. The shop, drivers, scoring code and checks were supplied. Both checks passed: `check_bellman_backup: all three tests passed` and `check_q_learning: all tests passed`.

The routes used the same shop, discount factor and exact scoring rule. The stochastic runs used the same ten seeds. In Part 3, Q-learning used 100,000 days per run and the sweep used 33,000 environment steps per run. In Part 4b, at K = 200, Q-learning again used 100,000 days per run and the sweep used 33,000. The routes had the same scoring rule, but different day budgets. Part 4c compared the sweep and Q-learning at matched budgets.

## 2. Why each route behaves as it does

Value iteration uses the transition and reward tables to calculate expected returns. Repeating the Bellman backup finds the optimal policy for this model. This is why I use its score as the benchmark. The result is optimal only if the model is correct.

The sweep only tries order-up-to rules. At K = 200, its regret was 983.3 tenge. The value-iteration policy was “order up to 6 when stock <= 2”, while the sweep picked level 4. A single order-up-to level cannot express that policy. This explains why the sweep's regret stayed at 983.3 when its budget grew from 29,700 to 99,000 days: more samples can help it choose among the rules it tries, but cannot add a new kind of rule.

Q-learning learns from sampled days and updates one state-action pair at a time. At K = 200, its mean regret was 46.2 at 30,000 days and 86.2 at 100,000 days. Its standard deviation across ten seeds also increased, from 40.5 to 108.2. This increase could be sampling noise rather than a real decline in performance. The step size decays with visits to each pair, and the exploration setting stays fixed. Different visit histories are one possible reason that runs vary, but these results do not prove that this caused the increase. The README also warns that more days alone do not guarantee lower regret.

## 3. What was measured

All scores are exact expected discounted returns from the starting stock in the endless shop. In Part 3, the optimum was 8,460.2 tenge. The sweep picked level 4 on all ten seeds and had mean score 8,460.2, standard deviation 0.0 and mean regret 0.0. Value iteration also scored 8,460.2 and used no environment days. Q-learning used 100,000 days per run; its mean score was 8,421.0, standard deviation 41.5 and mean regret 39.2. The sweep used 33,000 environment steps per run.

I chose K = 200 because Part 4a showed a clear gap at that fee without using the largest fee in the table. The sweep's regret was 352.1 at K = 100 and 983.3 at K = 200; at K = 300 it was 1,896.2.

At K = 200 in Part 4b, the optimum was 6,065.5 tenge. The sweep's mean score was 5,082.2, standard deviation 0.0 and mean regret 983.3. Q-learning's mean score was 5,979.3, standard deviation 108.2 and mean regret 86.2. Its lowest score was 5,691.6. Value iteration scored 6,065.5. The comparison used ten seeds; Q-learning used 100,000 days per run and the sweep used 33,000 environment steps per run.

Part 4c used these budgets:

- At 1,000 days, Q-learning's mean regret was 641.8, with standard deviation 355.3 and maximum regret 1,424.8. The sweep used 2,200 days; its mean regret was 1,004.2 and maximum regret was 1,192.5.
- At 3,000 days, Q-learning's mean regret was 351.4, with standard deviation 221.3 and maximum regret 747.6. The sweep used 2,200 days and had mean regret 1,004.2 and maximum regret 1,192.5.
- At 10,000 days, Q-learning's mean regret was 204.6, with standard deviation 203.2 and maximum regret 687.3. The sweep used 9,900 days; its mean regret was 1,004.2 and maximum regret was 1,192.5.
- At 30,000 days, Q-learning's mean regret was 46.2, with standard deviation 40.5 and maximum regret 135.5. The sweep used 29,700 days; its mean and maximum regret were both 983.3.
- At 100,000 days, Q-learning's mean regret was 86.2, with standard deviation 108.2 and maximum regret 373.9. The sweep used 99,000 days; its mean and maximum regret were both 983.3.

Q-learning had lower mean regret than the sweep at all five budgets. Its worst run was worse than the sweep's worst run at 1,000 days: 1,424.8 versus 1,192.5 regret. At each larger budget, Q-learning's maximum regret was lower than the sweep's. At the smallest budget, the sweep used 2,200 days because it needs at least two episodes; this exceeded the 1,000-day budget. At the 3,000-day budget it also used 2,200 days, which was below that budget.

I compare regret because it measures the gap from the optimum, including when a score is negative. Using the same seeds makes the stochastic routes easier to compare, and the standard deviation shows how much the result changes across runs.

## 4. The choice, and what would reverse it

I recommend value iteration for a manager who has a reliable model of the shop's transitions and rewards. At K = 200, it scored 6,065.5 tenge, used 24,882 backups and needed 0 environment days. Its measured runtime was 0.07 seconds on the machine used for the notebook. It finds the optimal policy for that model.

The recommendation depends on having a good model. If the manager does not have one and cannot estimate it reliably, Q-learning is the route I would consider, especially if a simulator is available. At K = 200 it had a mean regret of 86.2 after 100,000 days, lower than the sweep's 983.3. If those days have to come from a real shop, that is a serious cost. The sweep is simpler: at K = 0 its regret was 0.0, and at K = 50 it was 54.3. For the measured score from the starting stock, the simple rule was enough when there was no delivery fee.

## 5. What this comparison cannot settle

This comparison uses one synthetic shop, and the detailed three-route comparison uses one delivery fee, K = 200. The model is treated as correct throughout. If actual demand or costs differ, value iteration's optimal policy may no longer be optimal for the real shop.

The comparison also gives value iteration the transition and reward tables for free. A real manager would first need to estimate demand and rewards from historical data or experience, and collecting that data takes time. Those days of experience are not counted in value iteration's zero environment steps here. This could change the practical cost comparison.

I used the supplied Q-learning settings and did not tune them. The results do not show whether different step-size or exploration settings would do better. The stochastic routes were repeated on ten seeds, but that does not cover every possible run or shop. The `sec/run` values are approximate timings on the machine used for the notebook, not a general comparison of runtime.

A budget of 100,000 real shop days would take about 274 years, according to the README. So sample-based methods are costly if each day has to come from a real shop rather than a simulator. I would next test more seeds, other shop settings and other Q-learning settings before applying this recommendation beyond the model used here.

## 6. AI-use declaration

I used one AI tool: Claude (Anthropic), in a chat. I did all the main work on this assignment myself. I wrote the bellman_backup, epsilon_greedy, and q_update functions, drafted the text for both DECOMPOSITION.md and JUSTIFICATION.md, ran all the notebook cells, chose 
K=200 along with the final route, and checked every number against the printed output. I used Claude (Anthropic) in a chat only as an assistant: it helped explain the lab instructions, gave feedback on my drafts, checked the logic of my code after I wrote it, helped me read the output tables, and suggested a clean layout for DECOMPOSITION.md on GitHub. It never ran my notebook, and I am fully responsible for the submitted work.
