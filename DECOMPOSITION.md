# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems

The main objective is to find a suitable ordering policy for the shop, compare three computational approaches under the same conditions, and recommend a method based on experimental results.

### 1.1. Shop configuration

Define the shop environment, inventory states, available actions, reward structure, delivery fee, discount factor, and experimental settings. This subproblem provides a common environment for all three methods.

### 1.2. Order-up-to sweep

Evaluate possible target inventory levels using the shop simulator. Select the target level with the highest score and return its ordering policy.

### 1.3. Value iteration

Use the transition table and expected rewards to calculate state values through repeated Bellman updates. Extract an ordering policy from the calculated values.

### 1.4. Q-learning

Learn action values through interaction with the shop environment. Balance exploration and exploitation, update the Q-table using observed rewards, and extract a learned ordering policy.

### 1.5. Common policy evaluation

Evaluate all three policies using the same scoring function, discount factor, shop configuration, and ten random seeds. Collect comparable performance measurements.

### 1.6. Sensitivity and equal-budget experiments

Change the delivery fee and repeat the comparison while keeping the other conditions unchanged. Also compare the methods under the same number of days according to the supplied experimental procedure.

### 1.7. Analysis and recommendation

Compare the experimental results, explain the differences between the methods, identify limitations, and recommend a suitable approach for a shop manager.

### Completeness and boundaries

These seven subproblems cover all requirements of the assignment: environment configuration, three ordering strategies, common evaluation, sensitivity analysis, equal-budget comparison, and final recommendation.

The three strategy subproblems are separated because they use different sources of information and computational principles. Policy evaluation is independent of policy construction to avoid inconsistent scoring.

The sensitivity experiment reuses the existing strategy and evaluation components rather than implementing them again. The final analysis interprets the results without changing the algorithms.

## 2. Inputs, outputs and data flow

### Input and output specification

Let N be the number of possible inventory states, M be the number of possible actions, and K be the number of candidate target inventory levels. Their actual values are defined by the supplied shop environment.

| Subproblem | Inputs | Outputs |
|---|---|---|
| Shop configuration | Shop parameters (numeric values), delivery fee (float), discount factor (float), random seeds (integer list of length 10) | Shop configuration, simulator, valid states and actions, experimental settings |
| Order-up-to sweep | Shop simulator, candidate inventory levels (array of shape K), discount factor, experimental settings | Best target level (integer), ordering policy (mapping from states to actions), candidate scores (array of shape K) |
| Value iteration | Transition probabilities (logical shape N x M x N), rewards, discount factor, convergence tolerance (float) | State values (array of shape N), ordering policy, convergence information |
| Q-learning | Shop experience consisting of state, action, reward and next state, learning rate, exploration settings, discount factor, training budget | Q-table (array of shape N x M), learned ordering policy |
| Common policy evaluation | Three valid policies, shop simulator, scoring function, discount factor, ten evaluation seeds | Scores for each method and seed (logical shape 3 x 10), summary statistics |
| Sensitivity and equal-budget experiments | Original configuration, modified delivery fee, common day budget, strategy and evaluation components | Performance results under modified conditions and equal day budgets |
| Analysis and recommendation | Baseline results, sensitivity results, equal-budget results, computational principles | Method comparison, recommendation, limitations, written justification |

The array shapes describe the logical structure of the data. The actual representation depends on the supplied implementation.

### Data flow

1. Shop configuration defines the common environment and experimental settings.
2. The simulator is provided to the order-up-to sweep.
3. The transition table is provided to value iteration.
4. Observed shop experience is provided to Q-learning.
5. Each method returns an ordering policy.
6. All three policies are passed to the common evaluation component.
7. The sensitivity experiment modifies the delivery fee and repeats policy construction and evaluation.
8. The equal-budget experiment compares the methods using the supplied common day-budget procedure.
9. All experimental measurements are passed to the analysis component.
10. The final results are saved in results.json and interpreted in JUSTIFICATION.md.

### Data flow diagram

```text
Shop configuration
        |
        +--> Simulator --> Order-up-to sweep --> Policy 1
        |
        +--> Transition table --> Value iteration --> Policy 2
        |
        +--> Experience --> Q-learning --> Policy 3
                                     
        All three policies
                |
        Common policy evaluation
                |
        Baseline results
                |
        Sensitivity and equal-budget experiments
                |
        Experimental results
                |
        Analysis and recommendation
```

### Input validation and error handling

- Shop configuration: check that parameters are valid, the delivery fee is non-negative, and the discount factor is between zero and one, excluding one.
- Order-up-to sweep: check that candidate inventory levels are valid and that their scores are finite. Report a failure if no valid candidate can be evaluated.
- Value iteration: check that transition probabilities are valid and that rewards are finite. If the algorithm does not converge within its allowed computation budget, report non-convergence rather than claiming an optimal solution.
- Q-learning: check that observed states and actions are valid and that learning parameters are within their allowed ranges. Report unstable or invalid results instead of silently accepting them.
- Common policy evaluation: verify that each policy selects a valid action for every relevant state and that all methods use the same evaluation conditions.
- Sensitivity and equal-budget experiments: verify that only the intended condition changes in the sensitivity experiment and that the common budget is applied according to the supplied procedure.
- Analysis and recommendation: check that all reported numerical values come from the notebook outputs. Missing or invalid results must be reported as limitations.

## 3. Constraints, assumptions and the reason for the split

### Constraints

- The supplied shop environment, drivers, and scoring function must be used.
- Order-up-to sweep must rely on simulation rather than the transition table.
- Value iteration must use the transition model and Bellman updates.
- Q-learning must learn from observed experience without directly using the transition table.
- All three policies must be evaluated using the same shop configuration, discount factor, scoring rule, and ten random seeds.
- Only the delivery fee is changed in the sensitivity experiment.
- The equal-budget experiment must follow the same day-budget definition for all methods as specified by the supplied procedure.
- All reported numerical results must come from the executed notebook.
- The decomposition must be committed before notebook implementation begins.

### Assumptions

1. The shop simulator correctly represents the synthetic shop environment. This assumption affects all three methods and their evaluation.

2. The transition table represents the same environment as the simulator. This is especially important for value iteration and fair comparison.

3. The inventory state contains sufficient information for making ordering decisions. This supports the use of value iteration and Q-learning.

4. The supplied reward and scoring functions represent the shop manager's objective. This assumption affects policy selection and the final recommendation.

5. The ten evaluation seeds provide a useful sample of possible shop outcomes, although they cannot represent every possible outcome.

6. The selected training budget allows Q-learning to obtain useful experience, but convergence to an optimal policy is not guaranteed.

7. Changing the delivery fee does not require changing unrelated shop parameters.

8. Equal numbers of days provide a useful comparison under the supplied budget definition, but they do not necessarily represent equal computational costs or equal access to information.

### Reason for the selected decomposition

The selected decomposition separates environment configuration, policy construction, evaluation, additional experiments, and interpretation.

Keeping the three algorithms separate makes their information requirements and computational principles easier to understand. A common evaluation component ensures that their performance can be compared under consistent conditions.

The sensitivity and equal-budget experiments reuse the existing components, reducing duplication and making the results easier to reproduce.

### Alternative decomposition considered and rejected.

An alternative approach would be to create three independent pipelines, one for each algorithm. Each pipeline would configure the shop, construct a policy, evaluate its performance, and analyze the results separately.

I rejected this approach because it would duplicate the shop configuration and evaluation procedures. It could also introduce differences in random seeds, scoring rules, or experimental settings, making the comparison less reliable.

The selected decomposition avoids these problems by sharing the environment and evaluation components while keeping the learning and optimization methods independent.

### Most critical assumption

The most critical assumption is that the simulator, transition table, and observed experience represent the same underlying shop environment.

If this assumption is incorrect, the three methods may solve different problems. Their performance scores would not provide a fair basis for comparison, and the final recommendation could be misleading.
