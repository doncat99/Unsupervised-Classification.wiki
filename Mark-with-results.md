simclr result:
```
Adjusted learning rate to 0.00040
Train ...
Epoch: [499][ 0/97]	Loss 4.1483e-01 (4.1483e-01)
Epoch: [499][25/97]	Loss 4.1905e-01 (4.0530e-01)
Epoch: [499][50/97]	Loss 3.6730e-01 (4.0469e-01)
Epoch: [499][75/97]	Loss 4.0649e-01 (4.0249e-01)
Fill memory bank for kNN...
Fill Memory Bank [0/98]
Evaluate ...
Result of kNN evaluation is 88.14
Checkpoint ...
Fill memory bank for mining the nearest neighbors (train) ...
Fill Memory Bank [0/98]
Mine the nearest neighbors (Top-20)
Accuracy of top-20 nearest neighbors on train set is 79.71
Fill memory bank for mining the nearest neighbors (val) ...
Fill Memory Bank [0/20]
Mine the nearest neighbors (Top-5)
Accuracy of top-5 nearest neighbors on val set is 77.79
```

scan result:
```
Make prediction on validation set ...
Evaluate based on SCAN loss ...
{'scan': [{'entropy': 2.297581195831299, 'consistency': 0.4496375620365143, 'total_loss': -1.8479436337947845}], 'lowest_loss_head': 0, 'lowest_loss': -1.8479436337947845}
No new lowest loss on validation set: -1.8581 -> -1.8479
Lowest loss head is 0
Evaluate with hungarian matching algorithm ...
{'ACC': 0.8097, 'ARI': 0.6485809719579699, 'NMI': 0.7011760082309001, 'ACC Top-5': 0.9901, 'hungarian_match': [(0, 1), (1, 0), (2, 6), (3, 2), (4, 5), (5, 8), (6, 7), (7, 9), (8, 4), (9, 3)]}
Checkpoint ...
Evaluate best model based on SCAN metric at the end
{'ACC': 0.8188, 'ARI': 0.6622660554406747, 'NMI': 0.7094593736617972, 'ACC Top-5': 0.9877, 'hungarian_match': [(0, 1), (1, 0), (2, 6), (3, 2), (4, 5), (5, 8), (6, 7), (7, 9), (8, 4), (9, 3)]}
```

selflabel result:
```
Epoch: [199][ 0/50]	Loss 6.5844e-02 (6.5844e-02)
Epoch: [199][25/50]	Loss 5.8743e-02 (6.6024e-02)
Evaluate ...
{'ACC': 0.8774, 'ARI': 0.7615665604204411, 'NMI': 0.7878291503877671, 'ACC Top-5': 0.9899, 'hungarian_match': [(0, 1), (1, 0), (2, 6), (3, 2), (4, 5), (5, 8), (6, 7), (7, 9), (8, 4), (9, 3)]}
Checkpoint ...
Evaluate model at the end
{'ACC': 0.8774, 'ARI': 0.7615665604204411, 'NMI': 0.7878291503877671, 'ACC Top-5': 0.9899, 'hungarian_match': [(0, 1), (1, 0), (2, 6), (3, 2), (4, 5), (5, 8), (6, 7), (7, 9), (8, 4), (9, 3)]}
```