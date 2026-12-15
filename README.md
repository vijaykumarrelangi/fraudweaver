# FraudWeaver

Multi-agent transaction fraud detection. FraudWeaver compares each user with
their own normal behaviour and recommends allow, monitor, flag or block.
Synthetic data only. Actions are recommendations, not real blocks.

## How it works
1. A Random Forest scores the last 10 transactions.
2. An LSTM scores drift across those 10 transactions.
3. Coded rules check five known fraud patterns.
4. An LLM explains what changed.
5. A Judge checks the explanation and can send it back up to 2 times.
6. Cases that still fail are marked for human review.

Risk level and action come from fixed rules in code, not from the LLM.

## Run it in Google Colab
1. Open `FraudWeaver.ipynb` in Colab.
2. Add `OPENROUTER_API_KEY` in Colab Secrets. Never paste the key in a cell.
3. Run all cells and allow Google Drive access.
4. The last cell prints a link to the Streamlit app.

## Results (small synthetic test sets)
| Model | F1 | Simple baseline F1 |
|---|---|---|
| Random Forest (100 transactions) | 0.93 | 0.67 |
| LSTM (64 sequences) | 0.88 | 0.53 |

## Known limitations
- In the saved run, 3 of 4 genuine evaluation users were flagged.
- The free LLM hit its rate limit in that run, so many explanations used a
  template and the single-LLM comparison is not valid.

## Built with
Python, LangGraph, LangChain, PyTorch, scikit-learn, FAISS, Streamlit

The synthetic data generator was written with help from Claude.
