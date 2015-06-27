## Prerequisites
* For training models with large input files, one can do the training on a server by just copying the `train_models.sh` file to the server.
* Download weka to the server and make sure the weka.jar file is in the `CLASSPATH`
* Pre-process the input CSV files using SAIL by checking the Predicted option.
* Copy the final *.arff file from `$outputDir/original` directory. 

## Training the model
* Run the following command: `./train_model.sh <proprocessed_file.arff>`
* The model training will take a few hours depending on how big the data is and how much RAM the server has. We have trained our model using 10g of RAM. 
* One process is finished the model will be saved in `All_filtered_pos_SGD_10000_3.model` and the output of training will be saved in `train_model_pos_SGD_P_NoStop_10000_3.out`

## Using model in SAIL
* Open SAIL and in before clicking on next on the first tab select `Custom Model ...` from the model drop downs. (Default is `Word Model`)
* Run your analysis.

NOTE: Currently the `Word Model` is the default model and refers to the model trained by us. So every time you need to use your model, you have to select it from the `Custom model ...` option. 