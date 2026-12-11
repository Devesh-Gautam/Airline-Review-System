# Airline Review System

This project uses passenger review text to predict an airline's overall rating. The [analysis notebook](Probability_Random_Process_Final_Exam.ipynb) processes four review datasets, then uses the airline reviews and their ratings to learn which words are common at each rating.

## Run the notebook

From the repository root, run these commands in a Python 3 environment:

```sh
python -m pip install jupyterlab pandas numpy nltk seaborn
python -m jupyterlab Probability_Random_Process_Final_Exam.ipynb
```

Select a Python kernel from that environment and run the cells from top to bottom. On the first run, NLTK needs internet access to download any missing tokenizers and English stopwords.

## Score a review

Edit `new_review` in one of the prediction cells and rerun that cell. It prints a probability for each rating seen in the training data and reports the most likely rating. To try the model directly in another cell, use:

```python
probabilities = compute_rating_probabilities("Check-in was quick, but the cabin was cramped.")
print(max(probabilities, key=probabilities.get))
```

The model combines the frequency of each rating with word counts for that rating, using add-one smoothing. It skips unfamiliar words. If every word is unfamiliar, the most frequent training rating wins.

## Data

The notebook looks for each CSV beside the notebook and in the `content/` folder.

| File | What it contains |
| --- | --- |
| [airline.csv](content/airline.csv) | Flight reviews, overall ratings, and ratings for cabin staff, seat comfort, and other services |
| [airport.csv](content/airport.csv) | Airport reviews and ratings for queuing, terminal facilities, and staff |
| [lounge.csv](content/lounge.csv) | Lounge reviews and ratings for comfort, catering, cleanliness, and service |
| [seat.csv](seat.csv) | Seat reviews and ratings for legroom, width, aisle space, and storage |

