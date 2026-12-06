# Renaissance to Realism: Classifying Paintings by Art Movement

## Your task
Build a ConvNeXt model which takes images of paintings and classifies them by art movement.

## Software and Platform
Softwares used: Google Collab and Python 3.13.15

Add-ons: pandas 2.2.3, numpy 2.1.3, matplotlib.pyplot 3.10.0, seaborn 0.13.2, scikit-learn 1.6.1, joblib 1.6.0, torch 2.11.0, torchvision 0.26.0, timm 1.0.19, requests 2.32.4, pillow 11.3.0, shutil.

Platform: Windows

## Reproduction Steps
### What You'll Be Doing
You will clean and explore painting data, assign a single art movement label per painting, filter out missing or rare movements, and download/verify images. Next, you will train a pretrained ConvNeXt model in two stages (first the classification head with a frozen backbone, then full fine-tuning with a learning-rate schedule and class-weighted loss), and optionally run cross-validation before training a final model and evaluating it on the held-out test set with accuracy, F1, confusion matrices, predictions, and Grad-CAM visualizations. Though they are not strictly necessary for you to complete the code for this case study, more detailed instructions can be found in the `Instructions for Reproduction` portion of the README for the following repo: https://github.com/oliviapang/DS4002_Project_3
### Getting Started
1. Read the hook document and articles in the `Supplemental Material` folder.
2. Read the rubric.
3. Retrieve the raw data from this repo and upload it to your project repo.
4. Open the first notebook and get started.
### In the Notebooks
1. Complete TO DO items where instructued. Run code to get results.
2. If desired, change optional edit information to refine model performance.
3. You can compare your results to previous work found in the repo linked above.

## Documentation Map
```mermaid
graph TD
    %% Repository Root
    Repo[Repository]

    %% Top Level Folders & Files
    Repo --> Data[Data]
    Repo --> Scripts[Scripts]
    Repo --> Supplemental[Supplemental Material]
    Repo --> README_ROOT[README.md]
    Repo --> Hook[Hook.pdf]
    Repo --> Rubric[Rubric.pdf]

    %% Data Directory Chain
    Data --> D1[README.md]
    D1 --> D2[aic_paintings_movements_links.csv]

    %% Scripts Directory Chain
    Scripts --> S1[1_Cleaning_EDA_Script.ipynb]
    S1 --> S2[2_Build_and_Test_Model.ipynb]

    %% Supplemental Material Directory Chain
    Supplemental --> M1[A_comprehensive_review_of_convNeXt_architecture.pdf]
    M1 --> M2[Identifying_art_through_machine_learning_MoMA.pdf]
    M2 --> M3[rembrandt-through-the-eyes-of-the-machine.pdf]

    %% Color Styling
    classDef purple fill:#E1D5E7,stroke:#9673A6,stroke-width:1.5px,color:#000;
    classDef blue fill:#DAE8FC,stroke:#6C8EBF,stroke-width:1.5px,color:#000;
    classDef green fill:#D5E8D4,stroke:#82B366,stroke-width:1.5px,color:#000;

    class Repo purple;
    class Data,Scripts,Supplemental,README_ROOT,Hook,Rubric blue;
    class D1,D2,S1,S2,M1,M2,M3 green;
```
## References
[1] MoMA. "Identifying art through machine learning." https://www.moma.org/calendar/exhibitions/history/identifying-art.   
[2] A. Arias-Rosales, A.K. Wheelock, J.K. Moritz, P.R. LeDuc, and J. Cagan,  "Rembrandt through the eyes of the machine: Toward explainable Human–AI collaboration in painting attribution", *Proc. Natl. Acad. Sci. U.S.A.*, vol. 123, no. 45, Oct. 2026, https://doi.org/10.1073/pnas.2626989123  
[3] W. Ilham and A. Ahmad, "A Comprehensive Review of ConvNeXt Architecture in Image Classification Performance, Applications, and Prospects", *International Journal of Advanced Computing and Informatics*, vol. 2, no. 6, Feb. 2026, https://doi.org/10.71129/ijaci.v2i2.pp108-114
