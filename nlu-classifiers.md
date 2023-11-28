Classifiers are downloaded automatically during NLU setup by the [download_classifiers.sh](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_natural_language_processing/blob/kinetic/mbot_nlu_classifiers/common/setup/download_classifiers.sh) file. This is triggered during setup in [this](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_natural_language_processing/blob/kinetic/repository.debs#L24) line.

We manage our classifiers in [dantecloud](http://dantecloud.isr.tecnico.ulisboa.pt), specifically the [nlu_classifiers](http://dantecloud.isr.tecnico.ulisboa.pt/index.php/apps/files/?dir=/nlu_classifiers&fileid=47709) folder, available with the following login:

*  User: **socrob**
*  Password: `strcat(old_password, new_password)` (ask Oscar or Guilherme)

Add a classifier
====================

Train the network, see [nlu-training](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_documentation/wikis/nlu-training).

Your classifier should be in a tree such as:
```
root
     | - CLASSIFIER_NAME
           | - intent
           | - slots
```

Go to root and compress classifier as:

```bash
tar -zvcf CLASSIFIER_NAME.tar.gz CLASSIFIER_NAME
```

Upload the resulting file to cloud, share as link, copy link and place in [this](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_natural_language_processing/blob/kinetic/mbot_nlu_classifiers/common/setup/download_classifiers.sh#L8) file, as:

```python
n CLASSIFIER_NAME URL/download
```
where n is a number and you need to add `/download` after the URL from dantecloud.

Change default classifier
=====================

1.  Change to download your setup by modifying [this](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_natural_language_processing/blob/kinetic/repository.debs#L24) line (the classifier number at the end)
2.  Change the default classifier used in the NLU node  
3.  Add the dictionary (which you used to train the classifiers) to [this](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_natural_language_processing/tree/kinetic/mbot_nlu/common/resources) location
4.  Change the default dictionary used in the NLU node 