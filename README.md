# Danish-English Medical Translation

This project looks at bidirectional English-Danish translation (`en -> da` and `da -> en`) using `Helsinki-NLP/opus-mt-en-da` and `Helsinki-NLP/opus-mt-da-en` on a 1,500-pair sample (`random_state=42`) from a 22,699-row Danish-English dataset.

## Credits

I built this with Lin Thant and Charoensook Rungrapee, and added my own exploration of the 22,699-row dataset, the 1,500-row sample (`random_state=42`), text cleaning checks, BLEU and chrF evaluation, results/figures, and `presentation.pdf`.

## Dataset

* 22,699 parallel pairs (0 missing values, 0 duplicates)

* 1,500-pair sample (`random_state=42`)

* Source / link: 

## Models & Metrics

* `Helsinki-NLP/opus-mt-en-da` (English to Danish)

* `Helsinki-NLP/opus-mt-da-en` (Danish to English)

* Evaluated with BLEU and chrF

## Results

| Direction | Model | BLEU | chrF | 
| ----- | ----- | ----- | ----- | 
| English -> Danish | `Helsinki-NLP/opus-mt-en-da` |  |  | 
| Danish -> English | `Helsinki-NLP/opus-mt-da-en` |  |  | 

## Files

* `notebook/project.ipynb`

* `results/evaluation.csv`

* `results/figures/`

* `presentation.pdf`

* `requirements.txt`

* `README.md`

## How to Run

```
git clone https://github.com/akaree49/danish-english-medical-translation.git
cd danish-english-medical-translation
pip install -r requirements.txt

```

Open `notebook/project.ipynb` in Colab or Jupyter and run the cells.
