Welcome to the seed-services-cli wiki!

This primarily contains practical examples and how to's about dealing with content loading and other seed-related items.

The simplest description of this is a command-line interfaces to a number of django application backends.

Among other things, it allows for uploading of text messages and voice files into Seed's Stage Based Messaging application.

## Before you start

### DO

* Have lists of what's gone where and what has been loaded
* Have a standard way of applying new content into the project
* Be clear about what's going where
* Give yourself time to learn

### DONT

* Think you can have all of this in your head, it's far too complicated and monotonous
* Get frustrated, it's complicated if you haven't done it before

## Minimum requirements

* Command line python
* `pip`
* Stage Based Messaging systems auth tokens


## Setting up

* Create a virtual environment and activate it
* `pip install seed-services-cli`
* Create a config.yml file that looks as follows:

```
hub:
  api_url: http://stage-based-messaging.../api/v1
  token: xxxxxxx
identity_store:
  api_url: http://identity-store.../api/v1
  token: xxxxxxx
stage_based_messaging:
  api_url: http://stage-based-messaging.../api/v1
  token: xxxxxxx
```

* To make it easier, I use a wrapper bash script.
It just supplies all the requirements to the command line tool:

```
$ cat sc.sh 
#!/bin/bash

echo "Connecting to QA..."

DIR=/Users/bruce/scratch/seed-cli

echo $DIR/ve/bin/seed-services-cli --conf=$DIR/config.yml $*
$DIR/ve/bin/seed-services-cli --conf=$DIR/config.yml $*
```

* I can verify that this is working by typing the following:

```
(ve) bru:seed-cli bruce$ ./sc.sh sbm-messages
Connecting to QA...
/Users/bruce/scratch/seed-cli/ve/bin/seed-services-cli --conf=/Users/bruce/scratch/seed-cli/config.yml sbm-messages
Configuring section "stage_based_messaging" from "/Users/bruce/scratch/seed-cli/config.yml"
Configuring section "hub" from "/Users/bruce/scratch/seed-cli/config.yml"
Configuring section "identity_store" from "/Users/bruce/scratch/seed-cli/config.yml"
Getting messages
Found 1768 results (id, messageset, sequence_number, lang, text_content, binary_content):
6835,18,1,eng_NG,"Loss week 0, message 1",None
8889,21,1,ibo_NG,"Loss week 0, message 1",5661
8036,2,1,ibo_NG,"Pregnancy week 10, message 1",5002
6218,10,1,eng_NG,"Baby week 0, message 1",3838
```
I have 1768 results returned it works.

## Loading content

These can be loaded in two ways:

1. Via CSV
2. Via JSON

An example CSV file is here:

```
bru:seed-cli bruce$ cat ms6_pre_birth_voice.csv | head
messageset,sequence_number,lang,text_content,binary_content
6,1,eng_NG,"household: Pregnancy week 10, message 1","prebirth_household_eng/Week 10.mp3"
6,2,eng_NG,"household: Pregnancy week 11, message 1","prebirth_household_eng/Week 11.mp3"
6,3,eng_NG,"household: Pregnancy week 12, message 1","prebirth_household_eng/Week 12.mp3"
6,4,eng_NG,"household: Pregnancy week 13, message 1","prebirth_household_eng/Week 13.mp3"
6,5,eng_NG,"household: Pregnancy week 14, message 1","prebirth_household_eng/Week 14.mp3"
6,6,eng_NG,"household: Pregnancy week 15, message 1","prebirth_household_eng/Week 15.mp3"
6,7,eng_NG,"household: Pregnancy week 16, message 1","prebirth_household_eng/Week 16.mp3"
6,8,eng_NG,"household: Pregnancy week 17, message 1","prebirth_household_eng/Week 17.mp3"
...
```

This loads the messages into message set 6, with incrementing sequence numbers, in eng_NG language, with "household: <message>" as text, with an MP3 file loaded in the relative prebirth_household_eng directory.


