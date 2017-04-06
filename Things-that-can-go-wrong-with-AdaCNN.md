# Accuracy stuck at it's poorest
* Observations: Test Accuracy ~ 10% Validation Accuracy ~ 0%
* Could be due to having dropout, finetune operation, or using relus instead of leaky relus
* Finetuning op seems to be the culprit
* > Wrongly used Momentum can be bad

* Use the momentum only from the train dataset, don't use momentum from pool (set pool_momentum to zero)