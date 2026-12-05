# DECOMPOSITION — the task in named parts, before any code
<!-- STUDENT: replace -->

Replace this whole template with your own text. Delete the line above (the `STUDENT: replace`
marker) once you have, and delete these instructions and the guiding questions too. Keep the
numbered headings. Which dimension each section is graded against is in the README.

**Commit this file to your fork before you touch the notebook.** The commit order is part of the
evidence: this document is meant to be written *before* any code, from the task as the README states it.
(The GitHub web editor is enough: open this file in your fork, edit, commit.)

**The task you are decomposing:** *Given the shop, obtain an ordering policy by each of three routes
(order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one
condition of the shop changes, and recommend one route in writing.*

The guiding questions are prompts, not a form. Write in your own words; a table is fine where it is clearer.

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

Some steps share inputs and outputs, but they have different jobs. The shop rules produce `P` and `R`; the routes produce policies; the scoring rule evaluates those policies; and the comparisons feed the final results and explanation. I checked that the list covers Parts 1, 2a, 2b, 3, 4a, 4b, 4c and 5 in the README. The AI-use declaration is a submission requirement, so I will add it to `JUSTIFICATION.md`, but it is not a subproblem in finding and comparing policies.

I could combine value iteration and Q-learning into one “learning methods” step, but I keep them separate. Value iteration uses the model and expected updates. Q-learning learns from sampled days and updates one state-action pair at a time. They need different inputs and checks.

## 2. Inputs, outputs and data flow

(Dimension: Specification of Inputs, Outputs and Data Flow.)

- For each subproblem: what goes in and what comes out, with names and types (and shapes, where
  there are arrays)?
- How does data flow between the subproblems? Say which output feeds which input, in an order
  someone could follow. A small diagram or numbered list is fine.
- Could someone implement one subproblem from your description alone, without seeing the others? What
  does each one do when its input is wrong or its result is not usable (for example, when it does not
  converge, or when a route returns a policy that is not allowed)?

## 3. Constraints, assumptions and the reason for the split

(Dimension: Constraints, Assumptions and Justification of the Split.)

- Which constraints bear on which subproblem (what it may use, what it may not, what it must hold the
  same as the others)?
- Which assumptions are you making, and for which subproblem does each matter?
- Why this split and not another? Name **one specific alternative split you considered and rejected**,
  and say why you rejected it.
- Which single assumption would hurt your approach most if it were wrong?
