20News Example:

Source Data: https://github.com/vital-ai/vital-datasets/tree/master/20news

Instructions:

1. Install the vital-install distribution, including setting $VITAL_HOME environment variable. [more...](#install-vital)
1. Install the vitalhadoop module in $VITAL_HOME. [more...](#install-vitalhadoop)
1. Install the vitalpredict module in $VITAL_HOME. [more...](#install-vitalpredict)
1. Install the vital-examples module in $VITAL_HOME. [more...](#install-vital-examples)
1. Copy the domain jar 20news.1.0.0.jar into your $VITAL_HOME/domain-jar directory. [more...](#copy-domain-jar)
1. Copy the domain ontology into your $VITAL_HOME/domain-ontology directory. [more...](#copy-domain-ontology)
1. Make sure the dependencies of vitalhadoop and vitalpredict are configured, such as s3cmd and elastic-mapreduce script required for Amazon EMR. [more...](#install-dependencies)
1. Get a copy of the 20News source data.  It's convenient to keep this in $VITAL_HOME/vital-data. [more...](#copy-source-data)
1. Decompress the source data, with tar -xvzf 20news-bydate.tar.gz.
1. The Model URI defined in the 20News Ontology is: http://vital.ai/ontology/20news.owl#_20news_cbayes_model  [more...](#model-uri)
1. The Model type is defined in the ontology with the hasCategorizationAlgorithm property with value of "cbayes".  [more...](#model-type)
1. The features of the model are defined via annotations in the ontology. [more...](#model-features)
1. Convert the source data into the vital format using the convert_20news_to_vitalblock script. [more...](#convert-to-vitalblock)
1. Add target nodes to the input data using the insert_20news_target_nodes script. [more...](#insert-target-nodes)
1. Create a directory to use for input in S3.
1. Upload the vitalblock input file to your S3 input location.
1. Adjust the config file for vitalpredict for your input and output paths. [more...](#vitalpredict-config-file)
1. Start a cluster using vitalhadoop. [more...](#starting-a-cluster)
1. Run the vitalpredict script using your cluster ID on the command line and your config file. [more...](#running-vitalpredict)
1. The cluster will create the prediction model, resulting in a model jar file. [more...](#prediction-model)
1. The EMR logs will contain the confusion matrix and other statistics about the model and training.
1. The model jar file may be tested with the vitaleval script. [more...](#vitaleval)
1. The model jar file may be deployed in the vitalflow-predict flow server for categorization. [more...](#vitalflow-predict)
1. The model jar file may be used with the vitalpredict scripts for bulk categorization on Hadoop. [more...](#vitalpredict-bulk-categorization)

Notes on the Domain Ontology and Taxonomy:

1. The source ontology is here: ontology.owl [more...](#source-ontology)
1. The ontology may be viewed and edited with a GUI such as Protege [more...](#protege)
1. Add Model URI to ontology [more...](#add-model-uri)
1. Create taxonomy input file here: taxonomy.txt [more...](#taxonomy-input-file)
1. Run vitaltaxonomy script to create category individuals [more...](#run-vitaltaxonomy)
1. Merge individuals into ontology: ontology-merged.owl [more...](#merge-individuals)
1. Create Domain Jar using VitalSigns [more...](#create-domain-jar)
1. Note: the convert_20news_to_vitalblock script is dependent on the category names in the original dataset. [more...](#convert-20news-to-vitalblock-script)
1. Note: the vitalmap script may be used to convert one category name to another. [more...](#vitalmap)



## Install Vital
Instructions for vital-install installation here.

## Install VitalHadoop
Instructions for vitalhadoop installation here.

## Install VitalPredict
Instructions for vitalpredict installation here.

## Install Vital-Examples
Instructions for vital-examples installation here.

## Copy Domain Jar
Instructions for copying domain jar here.

## Copy Domain Ontology
Instructions for copying domain ontology here.

Note: only the vitalsigns command makes use of the domain ontology (to produce the domain jar).  However, it's best to keep the current domain ontology in $VITAL_HOME/domain-ontology in sync with the current domain jar.

## Install Dependencies
Instructions for installing dependencies here.

s3cmd
elastic-mapreduce

## Copy Source Data
Instructions for copying source data

## Model URI
The Model URI is the identifier for the model.  It will be unique within an ontology.

## Model Type
The Model Type is defined in the ontology. The type is a combination of the type of model, such as mahout, and the predictive algorithm to use, such as Bayes.  Currently all models are mahout with hasCategorizationAlgorithm property set to "cbayes" for Complementary Bayes.

## Model Features
The feature of the model are identified using annotations in the ontology.

## Convert To VitalBlock
The script convert_20news_to_vitalblock converts the source input data into the vitalblock format which is used as the universal data format throughout the components.

## Insert Target Nodes
The insert_20news_target_nodes inserts target nodes into the vitalblock input file.  This is what the prediction model will attempt to learn using the input features.

## VitalPredict Config File
Information about the vitalpredict config file here.

## Starting a Cluster
Information about starting a cluster with vitalhadoop here.

## Running VitalPredict
Information about running vitalpredict here.

## Prediction Model
Information about the Prediction Model here.

## VitalEval
Information on vitaleval script here.

## VitalFlow Predict
Information about using the model jar in Flow Server here.

## VitalPredict Bulk Categorization
Information on using the model jar in bulk categorization

## Source Ontology
Information on the source ontology

## Protege
OWL Ontology editor: http://protege.stanford.edu

## Add Model URI
Information on adding model URI

## Taxonomy Input File
Information on taxonomy input file

## Run VitalTaxonomy
Information on running the vitaltaxonomy script

## Merge Individuals
Information on merging the individuals into the ontology.

## Create Domain Jar
Information on using vitalsigns to create the domain jar from the ontology.

## Convert 20News to VitalBlock script
Information on the script

## VitalMap
Information on the vitalmap script





