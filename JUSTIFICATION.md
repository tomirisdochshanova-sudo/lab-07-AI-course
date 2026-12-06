# Lab 07 - Three Routes to an Inventory Policy

**Student:** Tomiris Doshchanova

## 1. Objective

The objective of this laboratory work is to compare three approaches to inventory management: order-up-to sweep, value iteration, and Q-learning.

All three methods were evaluated using the same shop parameters, discount factor, and scoring rule. The comparison focuses on policy quality, regret, stability, computational cost, and the amount of experience required.

## 2. How the Three Methods Work

### Order-up-to Sweep

The order-up-to sweep tests different target inventory levels using simulated episodes. It selects the level with the highest estimated performance.

This method does not require a transition probability table or Q-value updates. Its main advantages are simplicity and interpretability. However, it is limited to a predefined family of inventory policies.

### Value Iteration

Value iteration uses the transition probabilities and expected rewards of the environment. It applies Bellman backups to calculate the value of different actions and identify the optimal policy.

It does not require sampled days of experience because it has access to the mathematical model. Its main limitation is the need for an accurate model of the environment.

### Q-learning

Q-learning learns directly from experience without using the transition probability table. It observes the current state, selects an action, receives a reward, and observes the next state.

The epsilon-greedy strategy balances exploration and exploitation. The Q-learning update improves the estimated value of each state-action pair.

Unlike the order-up-to sweep, Q-learning can learn a different action for each inventory state. However, its performance depends on the amount of experience and random exploration.

## 3. Results on the Original Lecture Shop

The following results were obtained without a fixed delivery fee.

| Metric | Order-up-to sweep | Value iteration | Q-learning |
|---|---:|---:|---:|
| Runs | 10 | 1 | 10 |
| Mean score | 8460.2 | 8460.2 | 8421.0 |
| Standard deviation | 0.0 | 0.0 | 41.5 |
| Minimum score | 8460.2 | 8460.2 | 8341.5 |
| Maximum score | 8460.2 | 8460.2 | 8460.2 |
| Mean regret | 0.0 | 0.0 | 39.2 |
| Environment steps | 33000 | 0 | 100000 |
| Backups | 0 | 25476 | 100000 |
| Seconds per run | 0.83 | 0.01 | 4.39 |

Both the order-up-to sweep and value iteration achieved the optimal score of 8,460.2 tenge.

The sweep selected inventory level 4 in every run. Value iteration found the same policy: order up to 4 when the current stock is 3 or less.

Q-learning achieved a slightly lower mean score of 8,421.0 tenge and a mean regret of 39.2 tenge. Its standard deviation of 41.5 shows that the learned policy was not equally effective across all random seeds.

Value iteration was the fastest method in this experiment. However, it had access to the mathematical model, while the other methods required simulated experience.

For the original shop, I would recommend the order-up-to sweep when only a simulator is available. It is simple, easy to explain, and achieved the optimal score in every tested run.

## 4. Sensitivity Analysis and Selection of the Delivery Fee

A fixed delivery fee was introduced to investigate how changes in the environment affect the performance of the policies.

| Delivery fee | Optimal score | Best order-up-to score | Best level | Regret |
|---:|---:|---:|---:|---:|
| 0 | 8460.2 | 8460.2 | 4 | 0.0 |
| 50 | 7670.1 | 7615.7 | 4 | 54.3 |
| 100 | 7123.3 | 6771.2 | 4 | 352.1 |
| 200 | 6065.5 | 5082.2 | 4 | 983.3 |
| 300 | 5289.4 | 3393.2 | 4 | 1896.2 |
| 400 | 4568.7 | 1704.2 | 4 | 2864.5 |

The results show that the regret of the best order-up-to policy increases as the fixed delivery fee increases.

I selected a delivery fee of 300 tenge because it creates a clear difference between the optimal policy and the best order-up-to policy. Both policies still have positive scores, but the regret of the simple policy reaches 1,896.2 tenge.

With a fixed delivery fee, frequent small orders become expensive. A better strategy is to wait until inventory becomes sufficiently low and then order a larger quantity.

The simple order-up-to policy cannot independently control the ordering threshold and the target inventory level. This limitation explains its lower performance.

## 5. Comparison with a Fixed Delivery Fee

The three methods were compared again using a fixed delivery fee of 300 tenge.

| Metric | Order-up-to sweep | Value iteration | Q-learning |
|---|---:|---:|---:|
| Runs | 10 | 1 | 10 |
| Mean score | 3393.2 | 5289.4 | 5255.0 |
| Standard deviation | 0.0 | 0.0 | 51.1 |
| Minimum score | 3393.2 | 5289.4 | 5126.0 |
| Maximum score | 3393.2 | 5289.4 | 5289.4 |
| Mean regret | 1896.2 | 0.0 | 34.4 |
| Environment steps | 33000 | 0 | 100000 |
| Backups | 0 | 24618 | 100000 |
| Seconds per run | 0.71 | 0.02 | 4.41 |

The order-up-to sweep continued to select inventory level 4 in every run. However, its mean regret increased to 1,896.2 tenge.

Value iteration achieved the optimal score of 5,289.4 tenge. The optimal policy was to order up to 6 when the current stock was 1 or less.

Q-learning achieved a mean score of 5,255.0 tenge and a mean regret of 34.4 tenge. Even its minimum score of 5,126.0 tenge was higher than the score of the sweep.

These results demonstrate that Q-learning can learn a more flexible inventory policy without access to the transition model.

The zero standard deviation of the sweep does not mean that it is the best method. It consistently selects the best policy within its limited policy family, but that policy is not globally optimal.

## 6. Comparison Under Similar Experience Budgets

To investigate whether Q-learning performs better only because it receives more experience, both methods were compared under similar experience budgets.

| Budget | Q-learning mean regret | Q-learning SD | Q-learning max regret | Sweep days used | Sweep mean regret | Sweep max regret |
|---:|---:|---:|---:|---:|---:|---:|
| 1000 | 749.4 | 438.9 | 1506.4 | 2200 | 1973.0 | 2434.2 |
| 3000 | 367.9 | 322.0 | 1122.5 | 2200 | 1973.0 | 2434.2 |
| 10000 | 302.5 | 337.0 | 958.3 | 9900 | 1919.3 | 2126.4 |
| 30000 | 79.2 | 60.1 | 194.8 | 29700 | 1896.2 | 1896.2 |
| 100000 | 34.4 | 51.1 | 163.5 | 99000 | 1896.2 | 1896.2 |

Q-learning achieved a lower mean regret at every tested budget.

At 1,000 days, Q-learning achieved a mean regret of 749.4 tenge, compared with 1,973.0 tenge for the sweep.

At 30,000 days, the mean regret of Q-learning decreased to 79.2 tenge. With more experience, Q-learning generally improved its performance and became more stable.

In contrast, the sweep stopped improving at a regret of 1,896.2 tenge. Additional simulation cannot remove the structural limitation of its policy family.

The budgets are approximately equal rather than exactly equal. At the smallest budget, the sweep uses 2,200 days because it requires a minimum number of episodes. At the other budgets, it uses fewer days than Q-learning.

Despite these differences, the results provide evidence that the advantage of Q-learning is not explained only by a larger experience budget.

## 7. Recommendation to the Shop Manager

My recommendation depends on the information available to the manager and the operating conditions of the shop.

For the original shop without a delivery fee, I would recommend the order-up-to sweep if a simulator is available but the transition model is unknown. It achieves the optimal result and provides a simple inventory rule.

For the shop with a delivery fee of 300 tenge, I would recommend value iteration if an accurate mathematical model is available. It achieves the optimal score without collecting days of experience.

If the mathematical model is unavailable but a reliable simulator or sufficient experience is available, Q-learning is a suitable alternative. It learns a flexible policy and achieves a score close to the optimum.

The recommendation changes when the delivery fee increases because frequent small orders become less profitable. A flexible ordering policy becomes more valuable than a simple replenishment rule.

However, if experience is expensive or limited, Q-learning may not be practical. Learning through real business operations can create unnecessary costs and risks.

## 8. Limitations

The experiments were conducted using a simplified simulated shop. A real shop may have changing demand, uncertain supplier delivery times, seasonal effects, and other operational constraints.

The order-up-to sweep is limited by its predefined policy family.

Value iteration requires an accurate transition and reward model. If the model is incorrect, the resulting policy may not perform well in reality.

Q-learning requires experience and its results depend on random exploration. Its performance is not guaranteed to be optimal after a limited training period.

The random methods were evaluated using ten seeds. These results provide useful experimental evidence but do not guarantee the same performance in every future run.

The experience budgets were not exactly equal because the sweep evaluates complete episodes.

Environment steps, Bellman backups, and execution time measure different types of computational cost. They should not be treated as directly equivalent.

Execution times also depend on the machine used for the experiments.

## 9. Conclusion

The experiments demonstrate that the best method depends on the structure of the problem and the available information.

The order-up-to sweep is effective when the optimal policy belongs to its simple policy family.

Value iteration provides the optimal solution when the mathematical model is known.

Q-learning is useful when the model is unknown and the environment requires a more flexible policy.

The introduction of a fixed delivery fee demonstrated the limitations of the simple order-up-to strategy. The experience-budget experiment also showed that Q-learning maintained its advantage across all tested budgets.

Therefore, algorithm selection should consider policy flexibility, model availability, experience requirements, stability, and practical business constraints.

## 10. AI-use Declaration

I used ChatGPT as an AI assistant during the completion of this laboratory work.

ChatGPT helped me understand the assignment requirements and prepare the initial task decomposition. It explained the differences between order-up-to sweep, value iteration, and Q-learning.

All reported experimental values are based on the outputs of my executed notebook. 
