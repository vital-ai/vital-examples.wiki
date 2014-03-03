20News Example:

Source Data: https://github.com/vital-ai/vital-datasets/tree/master/20news

Instructions:

1. Install the vital-install distribution, including setting $VITAL_HOME environment variable. [more](#install-vital)
1. Install the vitalhadoop module in $VITAL_HOME. [more](#install-vitalhadoop)
1. Install the vitalpredict module in $VITAL_HOME.
1. Install the vital-examples module in $VITAL_HOME.
1. Copy the domain jar 20news.1.0.0.jar into your $VITAL_HOME/domain-jar directory.
1. Copy the domain ontology into your $VITAL_HOME/domain-ontology directory.
1. Make sure the dependencies of vitalhadoop and vitalpredict are configured, such as s3cmd and elastic-mapreduce script required for Amazon EMR.
1. Get a copy of the 20News source data (link provided above).  It's convenient to keep this in $VITAL_HOME/vital-data.
1. Decompress the source data, with tar -xvzf 20news-bydate.tar.gz.
1. The Model URI defined in the 20News Ontology is: --URI--  This is the ID of the model we will produce.
1. The features of the model are defined via annotations in the ontology.
1. Convert the source data into the vital format using the convert_20news_to_vitalblock script.
1. Add target nodes to the input data using the insert_20news_target_nodes script. This is what the prediction model will attempt to learn using the input features.
1. Create a directory to use for input in S3.
1. Upload the vitalblock input file to your S3 input location.
1. Adjust the config file for vitalpredict for your input and output paths.
1. Start a cluster using vitalhadoop.
1. Run the vitalpredict script using your cluster ID on the command line and your config file.
1. The cluster will create the prediction model, resulting in a model jar file.
1. The EMR logs will contain the confusion matrix and other statistics about the model and training.
1. The model jar file may be tested with the vitaleval script.
1. The model jar file may be deployed in the vitalflow-predict flow server for categorization.
1. The model jar file may be used with the vitalpredict scripts for bulk categorization.

Notes on the Domain Ontology and Taxonomy:

1. The source ontology is here: ontology.owl
1. Add Model URI to ontology
1. Create taxonomy input file here: taxonomy.txt
1. Run vitaltaxonomy script to create category individuals
1. Merge individuals into ontology: ontology-merged.owl
1. Note: the convert_20news_to_vitalblock script is dependent on the category names in the original dataset.
1. Note: the vitalmap script may be used to convert one category name to another.



## Install Vital
Instructions for vital-install installation here.

## Install VitalHadoop
Instructions for vitalhadoop installation here.




