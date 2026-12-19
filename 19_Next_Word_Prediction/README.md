# Next Word Prediction: Sherlock Holmes Stories

This project predicts the next word in the text of *The Adventures of Sherlock Holmes* (Project Gutenberg, 104,410 words). The last 10% of the book is held out as unseen test text, giving 9,305 next-word predictions. All settings were chosen on a validation part inside the training data; the test text was used once, at the end.

Reference: "Next Word Prediction Model" by Aman Kharwal, from the assignment's project list.
- Model: Embedding(100) → LSTM(150) → softmax, trained with adam for 100 epochs.
- Sequences: built line by line from the same Sherlock Holmes text.
- Reported result: training accuracy only (86.5%). There is no validation or test evaluation.

## Methods

- **Count-based tables:** most frequent word, previous-word table (bigram), and a mixed table. The mixed table interpolates the previous two words, the previous word and overall word frequency (0.6 / 0.3 / 0.1), backing off when a pair was never seen.
- **LSTM:** Embedding(100) → LSTM(150) → Dropout(0.5) → softmax, with EarlyStopping (patience 3).
  - The context ignores line breaks: the previous 16 words are used, because lines break mid-sentence.
  - Validation showed that a 256-unit LSTM and a two-layer LSTM were worse.
- **Combination:** a weighted average of LSTM and mixed-table probabilities. The LSTM weight (0.6) was chosen on validation.

## Results (unseen test text, 9,305 predictions)

| Method | Top-1 | Top-5 | Training top-1 | Training time |
|---|---|---|---|---|
| Most frequent word | 5.2% | 16.6% | – | – |
| Previous-word table | 14.6% | 32.4% | – | seconds |
| Mixed table (previous two + one words) | 15.5% | 34.1% | – | seconds |
| LSTM (stream context, Dropout, EarlyStopping) | 14.0% | 31.5% | 16.3% | 4.6 min |
| **LSTM + mixed table (weight 0.6)** | **15.6%** | **35.1%** | – | 4.6 min |
| Reference: LSTM, 100 epochs | 8.0% | 21.1% | 40.8% | 82.8 min |

## Key findings

- **Best method:** the combination of LSTM and mixed table. It makes almost twice as many correct first predictions as the reference.
- **LSTM on its own:** it does not memorise (16.3% training vs 14.0% test). It is still slightly behind the count tables, since one book is little data for a 7,755-word output layer.
- **The reference memorises:** measured with its own predictions, it is right 40.8% of the time on training data but only 8.0% on unseen text.
- **The reported training accuracy could not be confirmed:** Keras reported 82.6% training accuracy at epoch 100. Predictions on the same data give 40.8%, so only directly measured numbers are used in the comparison.

## Files

| File | Content |
|---|---|
| `Next_Word_Prediction.ipynb` | Notebook (English) |
| `Next_Word_Prediction_TR.ipynb` | Notebook (Turkish) |
| `next_word_lstm.keras` | LSTM model |
| `next_word_tokenizer.pkl` | Keras Tokenizer (word dictionary) |
| `next_word_tables.pkl` | Mixed-table counts and LSTM blend weight |
| `next_word_reference.keras` | Reference model (100 epochs), loaded so the notebook does not retrain it for 83 minutes |
| `*_history.csv` | Training histories |
| `sherlock.txt` | Text (Project Gutenberg) |

## Tools

Python, NumPy, pandas, Matplotlib, TensorFlow/Keras
