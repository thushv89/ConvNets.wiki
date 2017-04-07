# Accuracy stuck at it's poorest
* Observations: Test Accuracy ~ 10% Validation Accuracy ~ 0%
* Could be due to having dropout, finetune operation, or using relus instead of leaky relus
* Finetuning op seems to be the culprit
* **Wrongly used Momentum can be bad**
* Use the momentum only from the train dataset, don't use momentum from pool (set pool_momentum to zero)

# Things that can help
* Shuffling the data in pool when training with add/finetune
* Activations are taken from reduce_max instead of reduce_mean
* Adding a fraction of future reward (reward of the next action) to the current action reward (makes sense because for example, the accuracy increase of an add opeartion comes a bit later)
* Certain actions can be Really, ReaLLY, REALLY bad. So avoid taking them even stochastically (because it's going to take a lot to recover)