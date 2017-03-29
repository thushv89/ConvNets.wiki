## How Q-Learning was implemented previously

State space - {layer_id, distMSE, filter_count}
Action space - {(do_nothing,0),(finetune,0),(add,16),(remove,8)}

State History - {(s1,a1),(s2,a2),(s3,a3),(s4)}


## How Q-Learning implemented now

State space - {distMSE, filter_count_0, filter_count_1, filter_count_2, ...}

Action space is generated on the go, for each i th convolutional layer we have two separate actions as
* (do_nothing,0),...,(remove,8),...,(do_nothing,0) # i th element is (remove,8)
* (do_nothing,0),...,(add,16),...,(do_nothing,0) # i th element is (add,16)

E.g. Action space - For a network with 3 convolutaional layers
{[(remove,8),(do_nothing,0),(do_nothing,0)],<br/>
[(do_nothing,0),(remove,8),(do_nothing,0)],<br/>
[(do_nothing,0),(do_nothing,0),(remove,8)],<br/>
[(add,16),(do_nothing,0),(do_nothing,0)],<br/>
[(do_nothing,0),(add,16),(do_nothing,0)],<br/>
[(do_nothing,0),(do_nothing,0),(add,16)],<br/>
[(finetune,0),(finetune,0),(finetune,0)],<br/>
[(do_nothing,0),(do_nothing,0),(do_nothing,0)]}<br/>

State History - {(s1,a1),(s2,a2),(s3,a3),(s4)}
Phi function - {(s1,a1),(s2,a2),(s3,a3),(s4)} => {s1,s2,s3,s4}
