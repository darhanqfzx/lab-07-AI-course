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

1. Shop model. Input: the shop parameters and rules. The supplied transition_model(params) returns P of shape (actions, states, states) and R of shape (states, actions). Illegal orders have zero rows in P.

2. Common score. Inputs: the shop parameters, a TablePolicy whose probability table has shape (states, actions) and gamma. The supplied score_policy(params, policy, gamma) returns a single number which is the exact expected discounted return from the starting stock. The endless shop score requires gamma < 1.

3. **Order-up-to sweep.** Inputs: shop parameters, gamma, n_episodes and a seed. sweep_order_up_to returns a row for each level: the level, the mean simulated return and the standard error. run_order_up_to_sweep takes the level with the highest mean return, builds its policy and gets its exact score from score_policy.

4. Value iteration. The backup takes P, R, a Boolean legal action mask of shape (states, actions), a value vector of shape (states,) and gamma. It returns a Q table of shape (states, actions) with each legal entry being R[s,a] + gamma * sum(P[a,s,s_next] * V[s_next]). The driver then repeats this backup and returns a StrategyResult containing the policy, score and cost.

5. Q-learning. epsilon_greedy takes the Q table, the current state, epsilon, the legal action mask and a random number generator and returns one legal order. q_update takes the Q table, the state, the action, the reward, the next state, the step size, gamma and the mask. It then updates Q[state,action] in place to be closer to reward + gamma * max(Q[next_state, legal_actions]). The supplied driver will run the shop for a number of days and return a StrategyResult.

6. Original shop comparison. compare_strategies takes the shop, gamma, the three functions I provide, a Q-learning day budget, seeds and sweep settings. It returns a Comparison: one value iteration result and the sweep and Q-learning results for each seed. The rows contain the score and regret summaries, the number of environment steps, the number of backups and the time per run.

7. Delivery fee experiment. The fee alters the shop parameters. For the fee range we look at sweep regret versus the value iteration optimum. For the selected positive fee we run the three route comparison again. The outputs are the regret by fee results and the comparison for the selected shop.

8. Day budget experiment. Inputs: the shop, gamma, seeds and a list of day budgets. At each budget the sweep and Q-learning get the same number of days. The output is a comparison of their measured results at each budget.

9. Results and explanation. The notebook’s results are written out to results.json. Those results are also the basis for the explanation in JUSTIFICATION.md.

* Data flow: the shop parameters are used to build P and R and to run the shop simulator. P, R and the legal action mask go to value iteration and its check. The parameters and simulator go to the sweep and Q-learning; their functions are checked prior to the runs. Each route produces a policy which is then scored by score_policy. The scores feed into the comparisons in Parts 3 and 4. The results of the comparisons go to results.json and underpin the written explanation.

* Errors and unusable results. ShopParams will reject invalid shop settings with a ValueError. TablePolicy will reject a row if it is not a valid probability distribution or if it assigns probability to an illegal order. The value iteration driver will raise a ValueError if the backup returns the wrong shape or a non-finite value for a legal action and will raise a RuntimeError if the values don't converge by its sweep limit. If Q-learning picks an illegal order then InventoryEnv.step will raise a ValueError. The supplied checks will also raise an AssertionError if the backup, action chosen or update is not as expected.

## 3. Constraints, assumptions and the reason for the split

The lab has a few constraints. I can use the supplied shop and harness, but the parts I actually write are the value iteration backup, the epsilon greedy action selection and the Q-learning update. The notebook requires NumPy, it doesn't require an API key or a GPU. I have to keep the shop, discount factor and scoring rule the same in the main comparison. For the random routes I use the same seeds. In the fee experiment the delivery fee is the thing I vary. In the budget experiment the sweep and Q-learning get the same number of simulated days.

I'm assuming the shop rules and the demand probabilities are all fixed. The shop has zero delivery lead time, unmet demand is simply lost and there is no true terminal state. These assumptions are important for the state and the way the state is updated: stock is the only thing that constitutes the state in this shop and Q-learning should still look ahead when an episode is terminated by the calendar. The prices and the demand are all made up so the results are purely a comparison of the methods in this model rather than anything that can be taken as a recommendation for a real shop.

I broke the work down into shared setup, the three policy routes, the comparison experiments and the reporting. Another option would have been to structure it by route: finish the sweep, its comparisons and its write-up; then do the same for value iteration and Q-learning. I didn't go down that route as each route would then be assessed in a separate location. It's much easier to check that all three routes are using the same conditions if you keep the scoring rule and comparison steps together.

The biggest assumption that would be problematic if it were wrong is that the shop model is in fact the shop we're studying. Value iteration can only be optimal with respect to the transition probabilities and rewards that it is given. If the actual demand or actual costs are different in the real shop then its policy may not be the best policy in that real shop even if the value iteration calculations are correct.
