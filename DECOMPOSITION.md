# DECOMPOSITION — the task in named parts, before any code

The task: obtain an ordering policy for the shop by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes, and recommend one route in writing.

## 1. The subproblems

1. **Build the shop model.** The inputs are the shop rules: stock limits, legal orders, demand probabilities and daily costs and rewards. The supplied `transition_model(params)` uses these rules to return the transition table `P` and reward table `R`.

2. **Set the scoring rule.** Every policy gets the same exact score: its expected discounted return from the starting stock in the endless shop. The supplied `score_policy` does this.

3. **Choose an order-up-to level.** `run_order_up_to_sweep(params, gamma, n_episodes, seed)` tries each level using simulated episodes and picks the one with the highest mean return. It then scores that policy with `score_policy`. The choice can be noisy because it comes from samples; the final score is exact.

4. **Implement value iteration.** I write the Bellman backup. It uses `P`, `R`, the legal-action mask and the current value vector. The supplied driver repeats it and returns a policy when the values settle.

5. **Implement Q-learning.** I write ε-greedy action choice and the Q-table update. The supplied driver learns from sampled days and does not give the learner `P` or `R`.

6. **Compare the routes on the original shop.** I use the same shop, discount factor and scoring rule for all three. The sweep and Q-learning use the same seeds, so their results can be compared across runs.

7. **Try the delivery-fee change.** I first check how the sweep's regret changes across fees. Then I choose a positive fee and compare all three routes again.

8. **Try different day budgets.** I give the sweep and Q-learning the same number of simulated days at each budget and compare their results.

9. **Prepare the results and explanation.** The notebook's measurements go into `results.json`. I use those same measurements in `JUSTIFICATION.md` to explain my choice and its limits. I keep these together because both are based on the experiment results and are part of reporting those results.

Some steps share inputs and outputs, but they have different jobs. The shop rules produce `P` and `R`; the routes produce policies; the scoring rule evaluates those policies; and the comparisons feed the final results and explanation. The AI-use declaration is a submission requirement, so I will add it to `JUSTIFICATION.md`, but it is not a subproblem in finding and comparing policies.

Coverage check: Parts 1, 2a, 2b, 3, 4a–4b, 4c and 5 are covered by subproblems 1–3, 4, 5, 6, 7, 8 and 9, respectively.

I could combine value iteration and Q-learning into one "learning methods" step, but I keep them separate. Value iteration uses the model and expected updates. Q-learning learns from sampled days and updates one state-action pair at a time. They need different inputs and checks.

## 2. Inputs, outputs and data flow

(in progress)

## 3. Constraints, assumptions and the reason for the split

(in progress)
