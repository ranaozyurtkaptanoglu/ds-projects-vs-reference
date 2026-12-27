# Next Word Prediction: the Sherlock Holmes Text

This project predicts the next word in *The Adventures of Sherlock Holmes* (Project Gutenberg, about 105,000 words). The first 90% of the lines are used for training and the last 10% as unseen test text. Accuracy means the share of test words where the forecast equals the word that actually comes.

Our solution counts words with the pandas and Counter tools from class:
- Most frequent word: always suggest "the".
- Previous word table: for each word, the word that most often follows it in training.
- Two previous words table: the same count for two-word pairs, falling back to the previous word table for unseen pairs.

We also train an LSTM with the methods from class against memorisation: Keras Tokenizer and pad_sequences as in the reference, Embedding(100) → LSTM(150) → Dropout(0.5) → softmax, validation_split=.10 and EarlyStopping(patience=10, restore_best_weights=True).

Reference: "Next Word Prediction Model" by Aman Kharwal, from the assignment's project list.
- Keras Tokenizer, per-line word sequences, pad_sequences.
- Embedding(100) → LSTM(150) → softmax, adam, 100 epochs.
- It uses no test data and reports only the training accuracy (86.5%).
- Here it is trained once on our training lines (about 83 minutes), saved, and measured on the same test lines.

## Results (unseen test text)

- Most frequent word: 4.8%
- Previous word table: 12.9%
- Two previous words table: 13.5%
- LSTM with validation, Dropout and EarlyStopping: 13.2% (15.0% on its training data, 15 epochs)
- Reference LSTM: 8.0% (40.8% on its training data)

## Key findings

- Validation, Dropout and EarlyStopping raise the same LSTM from 8.0% to 13.2% on unseen text and almost remove the training–test gap.
- The count tables come very close to the LSTM and are built in seconds.
- The reference's high training accuracy comes from memorisation; without test data this does not show on its page.
- The tables' test also counts words missing from the training vocabulary as wrong, which the LSTMs drop, so the tables' measurement is the harder one.

## Files

| File | Content |
|---|---|
| `Next_Word_Prediction.ipynb` | Notebook |
| `sherlock.txt` | Data |
| `next_word_table.pkl`, `next_word_table3.pkl` | Previous word and two previous words tables |
| `next_word_lstm.h5` | LSTM with validation, Dropout and EarlyStopping |
| `next_word_reference.keras` | Reference LSTM, trained once and saved |

## Tools

Python, NumPy, pandas, Matplotlib, TensorFlow/Keras, joblib
