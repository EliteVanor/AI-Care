# AI Care: health-abnormality detection for elderly people from home cameras

AI Care watches an ordinary home security camera and alerts family members when an elderly person shows signs of a **fall**, a **stroke or faint** (lying somewhere unusual), or a **heart attack** (holding their chest). It was a 2022 student startup project in Hanoi. It won **2nd prize at Vietnam Social Challenger Sunny 2022**.

![Live detection on a home camera: people, beds, sofas and chairs are detected and tracked](docs/assets/demo.gif)

*Detection and tracking running on an EZVIZ C6N camera in a demo home. This clip is cut from the [84-second product video](https://drive.google.com/file/d/1XsUv4ArhJHU86zOnvMnleL_Tn-NE_Ukd/view).*

> **About this repo:** AI Care is 2022 to 2023 team work. I assembled this repository in 2026 from the team's original files, with AI assistance (Claude Code). No model, training or tracking code was changed: the notebooks are the 2022 originals, with only an API key removed.

## Why

- Vietnam had 11.4 million people over 60 in 2021, and a growing share of them live alone or with only a spouse.
- For stroke, treatment works best within the first 3 to 4 hours. An elderly person who lives alone may not be found in time.
- Wearables such as smartwatches only work if the person remembers to wear and charge them. A wall camera needs nothing from the person being monitored.

## How it works

```mermaid
flowchart LR
    A[Home camera<br/>video stream] --> B[Object detection<br/>YOLO: person, bed, sofa, chair]
    B --> C[Multi-object tracking<br/>StrongSORT + OSNet re-ID]
    C --> D[Posture classifier<br/>MobileNet: stand, sit, lie]
    C --> E[Chest-holding classifier<br/>MobileNet: yes / no]
    D --> F[Abnormality rules<br/>per tracked person]
    E --> F
    B -- bed and sofa boxes --> F
    F --> G[Alert in mobile app<br/>snapshot, replay, call]
```

1. **Detect.** A YOLO detector finds people and furniture (bed, sofa, chair) in each frame. All people share one class, `person`, so the detector stays small and accurate.
2. **Track.** StrongSORT links each person across frames. It uses an OSNet (`osnet_x0_25`) appearance model, so a person keeps the same ID after leaving and re-entering the frame.
3. **Classify posture.** A crop of each tracked person goes through a MobileNet classifier (stand, sit, lie). A second, separate MobileNet predicts chest holding. Chest holding is a separate model because, as a fourth posture class, it was often confused with the other three.
4. **Apply the rules.** Four rules turn noisy per-frame postures into events:

| Rule | Logic | Signals |
|---|---|---|
| **Stable posture** | In a 30-frame window, a posture counts as stable when it appears in more than 15 frames and other postures appear in fewer than 5. A track with no detections for 30 frames is dropped. | Removes single-frame errors and transitions |
| **Lying in an unusual place** | The person's stable posture is *lie*, and their box overlaps no bed or sofa. Overlap uses IoP (intersection over the person's box area). The rule fires when this holds in at least 95% of a window of frames. | Stroke or faint |
| **Fall** | The stable posture becomes *lie*, and the previous stable posture was *stand* fewer than N frames earlier. | Fall |
| **Chest holding** | The chest-holding classifier fires in at least Y of the last X frames. | Heart attack |

5. **Alert.** The [mobile app design](docs/functional-spec.md) sends a push notification with a snapshot. From the alert, the family can replay the event, open the live camera or call an emergency number. The backend design is in the [database schema](docs/database-schema.md).

## Data

All data was recorded on EZVIZ C6N cameras (1080p, up to 15 FPS), a cheap and common consumer model, in bedrooms and living rooms. The abnormal behaviors were acted out by team members, because real footage of falls and heart attacks is rare.

| Dataset | Size |
|---|---|
| Detection | 2,885 frames, 12,843 boxes (person, bed, sofa, chair) |
| Posture classification | 5,591 crops (stand, sit, lie) |
| Chest holding | 567 crops (chest holding or not) |
| Fall test set | 40 clips of 10 to 15 s (10 falls, 30 non-falls) |
| Stroke or faint test set | 40 clips of 10 to 15 s (10 lying in an unusual place, 30 not) |
| Heart attack test set | 40 clips of 15 to 20 s (10 chest holding, 30 not) |

## Results

All numbers come from the team's paper, [AICARE: Health Abnormality Detection of Elderly Automatically Using Deep Learning](docs/paper.pdf).

| Stage | Metric | Result |
|---|---|---|
| Detection (YOLOv7) | mAP / precision / recall | 99.3% / 98.5% / 98.9% |
| Tracking (StrongSORT), 2 sequences | MOTA | 98.9% and 97.5% |
| | IDF1 | 99.5% and 90.4% |
| Posture classification | F1 | 98.4% |
| Chest-holding classification | F1 | 96.4% |
| Fall detection, N = 30 frames | Accuracy on 40 clips | 87.5% (8/10 falls, 27/30 non-falls) |
| Stroke or faint detection, IoP 0.8, 300 frames | Accuracy on 40 clips | 95% (9/10 positives, 29/30 negatives) |
| Heart attack detection, X = 150, Y = 100 | Accuracy on 40 clips | 90% (8/10 positives, 28/30 negatives) |

The fall results show the main trade-off. A larger N catches more falls (9/10 at N = 50) but raises more false alarms (25/30 non-falls correct). The paper picks N between 30 and 50.

## Field deployment

The team installed **12 cameras**: 3 in two partner nursing homes (Diên Hồng and Orihome) and 9 in partner households. A doctor (Dr. Đặng Thủy) advised on the medical side.

## My role

I was on the AI team while in high school. My work covered the data, the field work and the pipeline decisions:

- **Data labeling.** I labeled images for the detection and posture datasets.
- **Data collection.** I acted out abnormal behaviors and recorded parts of the dataset.
- **Field partnerships.** I visited partner households and nursing homes with the team. I explained the system to them and helped set up the collaboration agreements that let us install the cameras.
- **Pipeline decisions & Parameter tuning.** Discussed in meetings to chose the models and the pipeline; reviewed code and hyperparameter tuning with the team. The code in this repo and in the tracking fork was written by my teammates.
- **Pitching.** I presented with the team at competitions.

## Recognition

- **2nd prize, Vietnam Social Challenger Sunny 2022** ([photo](docs/assets/recognition/vscs-2022-second-prize.jpg)). The 6-month incubation program was run by the Institute for Innovation and Development and The Happiness Foundation (SK Group). AI Care received 900 USD in round 1 and 1,200 USD in round 2 ([participation certificate](docs/assets/recognition/vscs-2022-participation-certificate.jpg)).
- **Top 20, GBA Business Challenge**, German Business Association in Vietnam ([list](docs/assets/recognition/gba-business-challenge-top20.jpg)).
- **Research paper** on the method, written for the RIVF 2022 conference ([PDF](docs/paper.pdf)).

## Repository layout

```
.
├── README.md
├── notebooks/
│   ├── 01_dataset_preparation.ipynb      # Roboflow export -> posture crops, train/valid/test split
│   └── 02_training_and_evaluation.ipynb  # train YOLO + 3 MobileNets, run tracking, TrackEval
├── docs/
│   ├── paper.pdf                # method and results
│   ├── pitch-deck.pdf           # business plan (market, model, finances)
│   ├── pitch-script.md          # pitch script (Vietnamese, with an English part)
│   ├── functional-spec.md       # mobile app scenarios (English translation)
│   ├── functional-spec.vi.md    # original (Vietnamese)
│   ├── database-schema.md       # 12-table ER diagram (Mermaid)
│   ├── team.md                  # team, authors, partners, credits
│   └── assets/                  # demo GIF, recognition photos
└── design/
    └── database-schema.drawio   # original ER diagram
```

The tracking and rule code is in the team fork [goatguy2310/Yolo_StrongSort_OSNet](https://github.com/goatguy2310/Yolo_StrongSort_OSNet) (see `track.py`). It is linked here, not copied, because it is GPL-3.0.

## Running the notebooks

The notebooks are the original Google Colab notebooks from 2022, kept with their outputs. They need:

- A Colab GPU runtime.
- A `ROBOFLOW_API_KEY` environment variable with access to the team's private Roboflow workspace (`ai-care`). The datasets are not public.
- The trained weights, which were stored in a team Google Drive and are not in this repo.

So the notebooks document what was done. They do not run end to end without the private data.

## Limitations

These are open issues in the 2022 work, written down so the numbers are read correctly:

- **Small, acted test sets.** Each abnormality was tested on 40 short clips with 10 positives, acted out by the team. One clip changes accuracy by 10 points on the positive class.
- **Possible frame leakage.** The detection split is 80/20 over frames taken from the same videos, so near-identical frames can land in both sets. The 99.3% mAP is likely optimistic for a new home.
- **The paper and the code differ.** The paper reports YOLOv7, an IoP threshold of 0.8 and a 300-frame window. The training notebook trains YOLOv5s, and `track.py` defaults to an overlap threshold of 0.5 and a 150-frame window.
- **Acted events only.** The evaluation used acted events, not real ones from the deployed cameras.

## Credits and license

AI Care was built by a team of students. See [docs/team.md](docs/team.md) for the full list. The paper was written by Minh Nguyen Hoang, Lam Nguyen Tung, Hoang Duong Minh, Khanh Nguyen Cong, Duc Duong Tran and Manh Nguyen Duc.

The contents of this repo are released under the [MIT License](LICENSE). The tracking fork keeps its own GPL-3.0 license.
