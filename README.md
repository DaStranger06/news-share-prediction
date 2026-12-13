# News share prediction

A Python notebook that asks whether you can guess how often a news article gets shared. The data is 1,003 articles with 22 columns, including the title, text, publish date, links, images and keywords.

It explores the data, adds features such as weekday and title length, then compares two models on a held-out 20% of the articles. The target is the log of the share count.

| Model | Mean squared error | R² |
|---|---|---|
| Linear regression | 1.375 | -0.470 |
| Random forest | 0.859 | 0.082 |
| Random forest, tuned | 0.854 | 0.087 |

So the answer here is: barely. The best model explains about 9% of the variation, and linear regression does worse than always guessing the average.

## Files

- `C191064_IT_Final.ipynb`: the notebook, with its output
- `news_share_data.xlsx`: the data

The notebook was written in Google Colab. To run it elsewhere, change `file_path` to point at the spreadsheet.
