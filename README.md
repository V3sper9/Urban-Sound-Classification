How to run our Project? 
Our submission contains 2 main folders and 2 documents, along with 2 additional supporting resources:
Code Folder (contains the .ipynb notebook, HTML file and requirements.txt)
Models and Datasets Folder (contains all trained models and datasets^)
Report 
README (this document)  
HTML file (inside the Code Folder)
requirements.txt file (inside the Code Folder)

First, please ensure you have the dependencies installed as listed in the requirements.txt file. 
To run our .ipynb code file on Google Colab, please take the following steps:
Please first mount Google Drive and make sure the folder structures match the paths used in the notebook. Please move the ‘models and datasets’ folder into the ‘code’ folder such that the notebook and the ‘models and datasets’ folder are at the same directory level. Then, upload the submission folder ‘IT1244_Team32_Project’ to My Drive in your Google Drive.
^The original raw audio data (stored as zip files) can be found in a Google Drive folder, as it is larger than 10MB. The link to the Google Drive folder can be found inside ‘models and datasets’.  To run the notebook without any changes, move the ‘Train.zip’ and ‘Test.zip’ files into the nested ‘data’ folder within ‘models and datasets’.
Execute the .ipynb in code block order (top to bottom) to load all of our models and view our plots.
Note that a GPU is recommended when running the notebook, especially for our deep learning models.


The notebook contains the full pipeline for data preparation, feature extraction, model training, tuning, and evaluation. We have also saved the final trained models and relevant dataset artifacts in the ‘models and datasets’ folder. These serve as a backup in case retraining is not feasible. However, the primary intended workflow is to run the notebook directly. Graders may also refer to the HTML file (inside the ‘code’ folder) for the pre-executed outputs within the notebook. 
