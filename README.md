# HealthSync -- AI-Based Multi-Disease Screening System

HealthSync is an AI-assisted, web-based multi-disease screening
prototype that brings image-based deep-learning models and
structured-data machine-learning models together in one application.
Users can select a screening category, provide the required medical
image or health information, and receive a model-generated screening
result through a unified interface.

> **Important:** HealthSync is an academic/research prototype. It is not
> a clinically validated diagnostic system and must not be used as a
> substitute for professional medical advice, diagnosis, or treatment.

## Key Features

-   **Unified screening platform:** One web application for multiple
    screening categories.
-   **Image-based screening:** Processes retinal fundus images, skin
    images, chest X-rays, musculoskeletal X-rays, and dental X-rays.
-   **Tabular-data screening:** Accepts structured health indicators for
    kidney, liver, and diabetes screening.
-   **Authentication and data services:** Firebase Authentication and
    Cloud Firestore integration.
-   **Modular backend:** Python FastAPI services handle input
    validation, preprocessing, model inference, and structured
    responses.
-   **Result presentation:** Displays model-generated labels, scores, or
    object detections according to the screening module.
-   **User workflows:** Includes dashboard, profile, screening, results,
    and history-oriented pages.

## Screening Modules and Models

  -----------------------------------------------------------------------
  Screening category      Model / approach        Input
  ----------------------- ----------------------- -----------------------
  Eye                     EfficientNetB0          Retinal fundus image

  Skin                    EfficientNetB0          Dermatoscopic image

  Respiratory             ResNet50                Chest X-ray

  Bone & Joint            DenseNet121             Musculoskeletal X-ray

  Dental                  Three YOLO11n models    Dental X-ray

  Kidney                  RBF-kernel Support      Structured health data
                          Vector Machine (SVM)    

  Liver                   Random Forest pipeline  Structured health data

  Diabetes                Tuned XGBoost           Health indicators

  Metabolic               XGBoost                 Structured health data;
                                                  frontend marked
                                                  **Coming Soon**
  -----------------------------------------------------------------------

The dental workflow uses separate models for quadrant detection, tooth
enumeration, and dental disease detection.

## Technology Stack

### Frontend

-   React 18
-   Vite 6
-   React Router DOM
-   CSS
-   Lucide React

### Backend and APIs

-   Python
-   FastAPI
-   Uvicorn

### AI / Machine Learning

-   TensorFlow / Keras
-   PyTorch
-   Ultralytics YOLO
-   scikit-learn
-   XGBoost
-   NumPy
-   Pandas
-   Pillow

### Authentication and Data

-   Firebase Authentication
-   Cloud Firestore

## System Architecture

HealthSync follows a modular, layered architecture:

1.  **Frontend:** React and Vite provide the user interface, navigation,
    forms, image uploads, and result pages.
2.  **Backend API:** FastAPI receives requests, validates inputs,
    applies module-specific preprocessing, runs inference, and returns
    JSON responses.
3.  **Model layer:** Individual deep-learning and machine-learning
    artifacts serve their respective screening tasks.
4.  **Identity and data layer:** Firebase Authentication manages user
    sign-in, while Cloud Firestore stores supported application data.

### Screening Workflow

1.  The user signs in and opens the dashboard.
2.  The user selects an available screening category.
3.  The application requests an image or structured health information.
4.  The frontend validates the required input and sends it to the
    corresponding API.
5.  The backend validates and preprocesses the input.
6.  The selected model performs inference.
7.  The API returns a structured prediction response.
8.  The frontend displays the result and any relevant explanation or
    warning.

## Model Evaluation

Model performance varies by screening task and evaluation dataset. The
project report records different evaluation splits, so the metrics below
should **not** be compared as if they came from one common benchmark.

  -----------------------------------------------------------------------
  Module                  Reported result         Evaluation status
  ----------------------- ----------------------- -----------------------
  Eye                     Macro F1: 45.37%; Micro Validation
                          F1: 52.69%              

  Skin                    Accuracy: 69.61%; Macro Held-out test
                          F1: 46.75%              

  Respiratory             Per-class F1:           Development
                          71.10%--97.80%;         
                          ROC-AUC: 0.730--0.899   

  Bone & Joint            Accuracy: 69.00%;       Validation
                          ROC-AUC: 81.78%         

  Dental                  mAP@50: 99.5%           Validation
                          (quadrant), 95.8%       
                          (enumeration), 47.2%    
                          (disease)               

  Kidney                  Accuracy: 98.75%; F1:   Test set of 80 records
                          98.99%                  

  Liver                   Accuracy: 76.07%;       Held-out test
                          ROC-AUC: 0.8086         

  Diabetes                Accuracy: 67.51%;       Held-out test
                          Recall: 83.53%;         
                          ROC-AUC: 0.8170         

  Metabolic               Accuracy: 76.78%; F1:   Held-out test; frontend
                          78.61%; ROC-AUC: 0.8387 marked Coming Soon
  -----------------------------------------------------------------------

These are the results documented in the project report, not guarantees
of real-world performance. Some modules have development or validation
results only, and some datasets are small or imbalanced. Model outputs
are experimental screening results, not clinical diagnoses.

## Getting Started

The report identifies the technologies and runtime requirements but does
not define a single verified set of repository-wide startup commands,
API URLs, or environment-variable names. Use the actual frontend and
backend folders and configuration files in your repository when
following these steps.

### Prerequisites

-   Windows 11, Linux, or macOS
-   Node.js and npm
-   Python environment
-   A Firebase project configured for Authentication and Cloud Firestore
-   Required model artifacts and their corresponding Python dependencies
-   A modern browser such as Chrome or Edge

### 1. Clone the repository

``` bash
git clone [https://github.com/PremPrajapati1/HealthSync-MultiDisease-Screening.git]
cd HealthSync-AI
```

### 2. Set up the frontend

Move into the frontend directory (use the actual directory name in your
repository), install dependencies, and start the Vite development
server:

``` bash
cd <frontend-directory>
npm install
npm run dev
```

### 3. Set up the backend

Open a separate terminal and move into the backend/API directory:

``` bash
cd <backend-directory>
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**

``` powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

``` bash
source .venv/bin/activate
```

Install the backend dependencies using the dependency file provided by
the project:

``` bash
pip install -r requirements.txt
```

Start the FastAPI application using the actual Python module and FastAPI
application variable in your backend:

``` bash
uvicorn <module_name>:<app_variable> --reload
```

### 4. Configure Firebase

1.  Create or select a Firebase project.
2.  Enable the authentication provider(s) used by the application.
3.  Configure Cloud Firestore.
4.  Add the Firebase client configuration using the environment-variable
    names expected by your frontend.
5.  Configure Firestore security rules to restrict users to their own
    permitted records.

Do not commit Firebase service-account files, private keys, API secrets,
or other credentials to GitHub.

### 5. Add model artifacts

Place the trained model files in the locations expected by the relevant
backend services. The report lists these artifact families:

-   Eye: EfficientNetB0 `.keras`
-   Skin: EfficientNetB0 architecture/configuration and weights
-   Respiratory: ResNet50 `.keras`
-   Bone & Joint: DenseNet121 `.keras`
-   Dental: three YOLO `.pt` files
-   Kidney: SVM Joblib bundle
-   Liver: Random Forest `.pkl` / Joblib pipeline
-   Diabetes: tuned XGBoost `.pkl`
-   Metabolic: XGBoost `.joblib`

Large model files and datasets may need to be stored outside Git and
downloaded or configured separately. Do not upload private or restricted
datasets without permission.

## Security and Privacy Notes

-   Use Firebase Authentication rather than storing passwords in
    application records.
-   Enforce user ownership and access restrictions with Firestore
    security rules.
-   Keep secrets and service credentials out of frontend source code and
    version control.
-   Use HTTPS and restrict CORS origins in production.
-   Validate uploaded file types, file sizes, and structured inputs on
    the server.
-   Avoid logging unnecessary personal or health information.

## Limitations

-   HealthSync has not undergone prospective clinical validation or
    regulatory assessment.
-   Model performance differs across categories and classes.
-   Some modules have validation/development evidence only; independent
    test evaluation is not available for every model.
-   Some datasets are small, imbalanced, or have limitations in source
    and label verification.
-   False-positive and false-negative predictions are possible.
-   Metabolic screening is marked as **Coming Soon** in the frontend.
-   Production hosting, monitoring, privacy governance, and disaster
    recovery are not established by the project report.

## Future Improvements

-   Complete independent test evaluation for models that currently have
    validation/development results.
-   Improve minority-class representation and annotation quality.
-   Review false-positive and false-negative cases with domain experts.
-   Perform external validation across institutions and populations.
-   Evaluate probability calibration and uncertainty reporting.
-   Complete and verify the metabolic user workflow.
-   Strengthen security, privacy controls, automated testing, and
    deployment workflows.
-   Conduct usability and accessibility testing.

## Project Team

-   **Prem Kumar**
-   **Himanshu**
-   **Sunny Rai**

## Disclaimer

HealthSync is intended for educational, research, and preliminary
screening workflow demonstration only. It does not provide medical
diagnoses and must not be used to make treatment decisions. Always
consult a qualified healthcare professional for medical concerns.

## Acknowledgements

The project uses publicly identified research datasets and open-source
frameworks/libraries as documented in the project report. Please consult
the report's references and the original dataset and software licenses
before reuse or redistribution.
