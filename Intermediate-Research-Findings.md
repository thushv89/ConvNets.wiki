## CNN Model 
* Using Training data velocities for pool optimization does not work well. It's recommended to update a separate sets of velocity variables for pool and training data
* Dropout did not work well in the incremental settings (Trained with Momentum and Pooled with SGD)

## Q-Learner
* Should not use a single function approximator since the model can explode due to the predictions being used to create the target values
* The reward should be something that goes to negative (i.e. shouldn't always be positive)
* Peanalize Invalid actions
* Remove op should be peanalized harsher than add operations as not doing so can lead to removing too many filters
* Use a lower discount rate to increase the effect of the current reward

