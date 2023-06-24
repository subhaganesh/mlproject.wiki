Welcome to the mlproject wiki!
setup the project with github- mlproject.egg.info
                               src
                                 __init__.py
                               create new environment (venv)
                               setup.py
                               requirements.txt
                               .gitignore
                               README.md
project structure- logging.py
                   exception_handling.py
notebook- notebook
            data
             studentperformance.csv
          EDA.ipynb  
          model training.ipynb
data_ingestion-artifacts
                data.csv
                train.csv
                test.csv
               src
                components
                  data_ingestion.py
data_transformation-artifacts
                      preprocessor.pkl
                    src
                      components
                        data_ingestion.py
                        data_transformation.py
                    utils.py
                    requirements.txt
model_training & evaluating-artifacts
                            model.pkl
                          src
                            components
                              data_ingestion.py
                              model_trainer.py
                          utils.py
model_hyperparameter_tuning- add code in model_training
create_prediction using flask web app-src
                                        pipeline
                                          predict_pipeline.py
                                       utils.py
                                       templates
                                          index.html
                                          home.html
                                       app.py
               

