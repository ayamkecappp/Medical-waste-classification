## Data
- Images used: 9634 (unreadable: 1)
- Train 6743, validation 1445, test 1446
- Training images per class before oversampling: 210 to 591 (2.81:1)
- Training images after oversampling: 9831 (1.41:1)
- Exact duplicates between test and train/validation: 24

## CNN
- Training accuracy: 31.59% (epoch 1) to 88.39% (epoch 44)
- Training loss: 2.0866 to 0.3011
- Epochs run: 44 of 100 (early-stopping patience 10)
- Best validation loss: 0.2222 (epoch 34); weights from this epoch were restored
- Best validation accuracy: 94.39% (epoch 42)
- Highest F1: test_tube (1.00), medical_cap (1.00), medical_glasses (0.99), urine_bag (0.99), mask (0.98)
- Lowest F1: glove_single_latex (0.37), glove_pair_latex (0.68), glove_single_nitrile (0.75), glove_pair_nitrile (0.83), glove_single_surgery (0.90)
- Most frequent errors (true -> predicted): glove_single_latex -> glove_pair_latex (33), glove_single_nitrile -> glove_pair_nitrile (20), glove_single_surgery -> glove_pair_surgery (6), glove_pair_latex -> glove_single_latex (6), syringe_needle -> syringe (5)

## GoogLeNet
- Training accuracy: 69.85% (epoch 1) to 90.69% (epoch 44)
- Training loss: 0.9412 to 0.2586
- Epochs run: 44 of 100 (early-stopping patience 10)
- Best validation loss: 0.1362 (epoch 34); weights from this epoch were restored
- Best validation accuracy: 94.88% (epoch 41)
- Highest F1: tweezers (1.00), syringe (1.00), metal_equipment_packaging (1.00), medical_cap (1.00), mask (1.00)
- Lowest F1: glove_pair_latex (0.78), glove_single_latex (0.80), glove_single_nitrile (0.86), glove_pair_nitrile (0.87), glove_pair_surgery (0.92)
- Most frequent errors (true -> predicted): glove_pair_latex -> glove_single_latex (9), glove_single_latex -> glove_pair_latex (9), glove_single_nitrile -> glove_pair_nitrile (6), glove_pair_nitrile -> glove_single_nitrile (6), glove_pair_surgery -> glove_single_surgery (4)

## CKAN
- Training accuracy: 29.18% (epoch 1) to 67.90% (epoch 25)
- Training loss: 3.9002 to 2.4319
- Epochs run: 25 of 100 (early-stopping patience 10)
- Best validation loss: 1.5573 (epoch 15); weights from this epoch were restored
- Best validation accuracy: 78.34% (epoch 24)
- Highest F1: medical_cap (0.98), mask (0.98), urine_bag (0.97), syringe (0.85), syringe_needle (0.84)
- Lowest F1: glove_pair_nitrile (0.18), glove_single_latex (0.39), glove_pair_latex (0.55), metal_equipment_packaging (0.65), glove_single_nitrile (0.66)
- Most frequent errors (true -> predicted): glove_pair_nitrile -> glove_single_nitrile (44), glove_single_latex -> glove_pair_latex (24), glove_pair_surgery -> glove_single_surgery (19), shoe_cover_pair -> shoe_cover_single (18), test_tube -> medical_glasses (16)

## Model comparison
    Model Test Accuracy Test Loss Macro-Precision Macro-Recall Macro-F1 Weighted-F1
      CNN        92.19%    0.1924            0.92         0.91     0.91        0.92
GoogLeNet        95.92%    0.1102            0.95         0.95     0.95        0.96
     CKAN        76.83%    1.6186            0.80         0.75     0.74        0.75
