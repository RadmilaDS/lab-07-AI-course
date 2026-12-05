# Justification

## 1. What was held identical

I scored every finished policy in the same continuing shop, starting with stock 5 and using a discount factor of 0.95. The exact scorer gives the expected discounted profit, so its result for a fixed policy is the same every time. I used the same 10 seeds for the sweep and Q-learning so the runs could be compared in pairs. Value iteration uses the table directly, so there is no random seed for that route.

I filled in the value-iteration backup, the choice between a random legal action and the best legal action, and the Q-learning update. The shop, the sweep, the training loops and the scorer were supplied. Both built-in checks passed. They show that the functions give the expected answers on small examples. The full comparison shows how the resulting policies perform in this shop.

## 2. Why each route behaves as it does

The sweep tries stocking targets in the simulator. Once it chooses a target, it orders whenever stock is below that level. This was enough in the original shop, where the optimal policy also tops up to a single level. With a delivery fee, waiting to combine orders can help. Running more simulations can improve the choice of target, but it cannot give this policy a separate reorder point.

Value iteration uses the transition table to average the value of all possible next stock levels. It discounts that average, adds the expected profit from today's order and picks the best legal action. A discount below one reduces the effect of errors in future values each time the backup is repeated. This works well when the table is reliable. If real demand differs from the table, the best policy for the table may perform poorly in the shop.

Q-learning uses the observed reward and the best legal next action to adjust one entry in its table. Random legal orders help it learn about actions it might otherwise skip. Some stock and order combinations may still be seen rarely, which can leave their estimates weak. The last day of an episode still has a next-stock value because the calendar reset only cuts off the sample.

## 3. What was measured

The main comparison used 33,000 simulation days per sweep run and 100,000 per Q-learning run. Value iteration used zero simulation days. The learner started with alpha 0.5, with a half-life of 50 visits per state and action, and used epsilon 0.2. I kept these settings and the seed list fixed when the fee changed. I use regret because it shows how far each policy falls below the best score for its own shop. Raw scores also fall when the shop itself becomes more expensive to run.

At fee 0, the sweep chose target 4 in all 10 runs and matched value iteration at 8,460.2 tenge. Q-learning averaged 8,421.0, with a standard deviation of 41.5 and scores from 8,341.5 to 8,460.2. Its average regret was 39.2 tenge. Value iteration used 25,476 expected backups. A model backup uses a distribution of outcomes, while each Q update uses one observed day, so the counts describe different kinds of work.

I chose a fee of 300 tenge because the scan showed a clear gap even for the best fixed target. At this fee, the sweep again chose target 4 in all 10 runs and scored 3,393.2. Value iteration scored 5,289.4 using 24,618 expected backups. It waits until stock is at most 1 and then orders up to 6. This saves some deliveries by grouping orders. Q-learning averaged 5,255.0, with a standard deviation of 51.1 and scores from 5,126.0 to 5,289.4. The sweep's regret was 1,896.2 and Q-learning's average regret was 34.4.

At fee 300, each route that used the simulator got exactly 2,200 days per seed in the smallest matched run. Q-learning had mean regret of 475.6 and a worst observed regret of 1,121.1. The sweep had mean regret of 1,973.0 and a worst observed regret of 2,434.2. At 33,000 days each, the Q-learning mean fell to 89.8, and the sweep still had mean regret of 1,896.2. The 1,000-day row is useful for seeing the driver's minimum, but it is an uneven comparison because the sweep used 2,200 days in that row.

## 4. The choice, and what would reverse it

I would choose value iteration for a manager who has a reliable demand and reward table for this small shop. At fee 300 it saves 1,896.2 tenge in discounted regret compared with the sweep and 34.4 compared with the average Q-learning run at the main budgets. It needs no sampled days once the table is available. In a real shop, a day spent trying a poor order can mean lost sales or extra stock, and building and checking the table also takes work.

If the manager has a simulator but no reliable table, my choice depends on the delivery fee. At fee 0 I would use the sweep because it found the best target in every run and staff only need to remember a single number. At fee 300 I would use Q-learning if the simulator gives realistic experience. It beat the sweep on average even at the smallest equal budget and had lower worst observed regret there. If training would have to happen in the live shop, I would first check whether the manager can afford exploratory orders and get enough useful observations.

## 5. What this comparison cannot settle

At fee 300 the average Q-learning gap from value iteration was 34.4 tenge, which is smaller than its score spread of 51.1 measured by standard deviation. Some runs reached the optimum. With 10 seeds, the worst run in the table tells me what happened in this experiment, but it gives limited information about rare bad outcomes.

The comparison used one demand model, one start stock and fixed learner settings. It did not measure stockouts during training or test whether the policy still works when demand changes. I would repeat the matched runs with fresh paired seeds and a different demand pattern before using the ranking to make a real ordering decision

## 6. AI-use declaration

I used Codex to write the calculation code and run the notebook. The notebook calculated the scores, regret, and how much the results varied across seeds. Codex helped me compare the results with and without the delivery fee
