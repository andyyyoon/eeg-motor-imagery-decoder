# EEG motor imagery decoder

Can a decoder tell from someone's EEG whether they are imagining moving their hands or their feet, and does it still work on a recording it has never seen?

I compared six decoders on 35 people, locked the best one, then tested it on 35 new people.

## Results

Participants 36-70, tested on an imagery run left out of training. Guessing scores 0.50.

| Decoder | Balanced accuracy (95% CI) | People above chance |
| --- | --- | --- |
| Baseline: band power + logistic regression | 0.655 (0.607-0.703) | 14 of 35 |
| **Locked: Riemannian tangent space + movement runs** | **0.733 (0.682-0.785)** | **25 of 35** |
| Locked decoder, left vs right hand | 0.715 (0.667-0.763) | 20 of 35 |
| Control: 8 forehead electrodes only | 0.534 (0.502-0.566) | not tested |

- The locked decoder beat the baseline by 0.078 on average (Wilcoxon p = 0.00017) and improved 26 of 35 people.
- It had scored 0.74 on the 35 people I chose it on, so the result held up on new people.
- "Above chance" means p < 0.05 in a 1,000-shuffle permutation test, corrected for testing 35 people (Benjamini-Hochberg).

## How it works

1. **Clean:** re-reference to the average electrode and keep 7-30 Hz, the range where imagined movement changes brain rhythms.
2. **Cut:** take 0.5 to 3.5 seconds after each cue.
3. **Describe:** turn each trial into a covariance matrix, which records each electrode's power and how electrodes vary together, then project it into a tangent space.
4. **Classify:** logistic regression, trained separately for each person.
5. **Test:** leave out one whole imagery run, train on the rest, and rotate.

## Run it

Open `EEG_motor_imagery_decoder_v3.ipynb` in Google Colab and choose **Run all**. The first cell installs what Colab lacks, and the data downloads automatically. A full run took about 45 minutes on Colab.

To run it elsewhere: `pip install -r requirements.txt`

## Limits

- One recording session per person, so this does not show the decoder works on a different day.
- 45 imagery trials per person for each task.
- Each person needs their own model. Transfer between people is not tested.
- Analysis is offline, not real time, and the participants were healthy volunteers.
- 10 of 35 people were not clearly above chance.

## Data

[EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) on PhysioNet, loaded through [MNE-Python](https://mne.tools).

- Schalk et al. (2004), *BCI2000: A General-Purpose Brain-Computer Interface (BCI) System*, IEEE Transactions on Biomedical Engineering 51(6).
- Goldberger et al. (2000), *PhysioBank, PhysioToolkit, and PhysioNet*, Circulation 101(23).

## Author and collaborator

- **Author:** Andy Yoon, Harvard '29 (Neurobiology)
- **Collaborator:** Claude, Anthropic's AI assistant

I used Claude, an AI assistant, to help write, review and correct the code.
