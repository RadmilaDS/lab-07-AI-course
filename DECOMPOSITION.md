# Decomposition

## 1. The subproblems

1. **Set the comparison conditions.** Describe the original shop and plan a second run with a positive delivery fee. Set the discount, starting stock, seeds and day budgets.
2. **Find a stocking target by simulation.** Try each legal shelf target and choose the one with the best simulated return.
3. **Plan from the transition table.** Use value iteration to find the best legal order at each stock level.
4. **Learn from experience.** Let Q-learning choose orders, observe rewards and update its estimates one day at a time. Extract a greedy policy after training.
5. **Score and compare the policies.** Use the same exact scoring function for all three routes. Record regret, variation across seeds and the work each route uses. Repeat with the changed fee and compare the two simulation-based routes on equal actual days.
6. **Make a recommendation.** Use the recorded results to explain which manager should choose each route and where the evidence runs out.

The three search methods end when they produce a policy. A separate scorer measures each policy after that point, so the simulator used to choose a target never sets the final score.

## 2. Inputs, outputs and data flow

| Subproblem | Inputs | Outputs and checks |
| --- | --- | --- |
| Conditions | Shop parameters, positive test fee, starting stock, discount, seed list and budgets | Two shop settings and one comparison plan. Check that the fee is the only shop parameter changed and that the starting stock is legal. |
| Target sweep | Simulator, legal target levels, seed and simulation budget | Chosen target, policy and actual days used. Check that all tested targets receive equal simulation effort and report whole-episode rounding. |
| Value iteration | Transition probabilities shaped (actions, states, states), expected rewards and legal-action mask shaped (states, actions), discount and tolerance | Value for each stock level, policy and number of backups. Check that transitions sum to one for legal actions. If the stopping test fails, report it before using the policy as the optimum. |
| Q-learning | Legal actions, seed, learning settings and observed tuples of stock, order, reward and next stock | Q-table shaped (states, actions), greedy policy and observed days. Check that exploration and the next-state maximum use legal actions. Flag invalid transitions or nonfinite estimates for legal actions. |
| Evaluation | One legal order per stock level from each policy, its work counts, and the matching shop model | Exact discounted score, regret and seed summary. Check that policies are legal and that regret is nonnegative up to numerical rounding. |
| Recommendation | Notebook tables and the information each route needs | A choice for a named kind of manager, conditions that would change it and limits. Check each numerical claim against notebook output. |

The settings feed the three policy builders. Each builder returns a policy vector and a work count. The scorer evaluates those policies from the same starting stock using the model for the matching fee. The fee scan guides the choice of a positive fee. At that fee, the day-budget run sends its results to the same scorer. The notebook and results file then supply the evidence for the written choice.

## 3. Constraints, assumptions and justification of the split

- Give each method only the information it needs to build a policy. The sweep uses a simulator. Value iteration uses the full table. Q-learning sees individual days. The common scorer may use the exact model for every policy.
- Keep the discount, initial stock, scoring rule and seed list fixed. Count actual simulator days for a matched budget. Record model backups separately because one backup can use several possible outcomes.
- Treat the shop as continuing. The calendar ends an episode for data collection, so the Q update still uses the future value of the observed next stock.
- I considered splitting the lab into the baseline run, the fee run and the budget run. That would repeat the same scoring and legal-action checks in several places. With separate policy builders and one scorer, I can check an algorithm once and use it in each condition.
- The most important assumption is that current stock is enough to describe the shop. If demand depends on hidden information such as weekdays or promotions, the exact ranking in this experiment may give the manager a poor choice
