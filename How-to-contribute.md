# How to contribute to this project

This is a open source project so, if you want, you can contribute to this project.

## Structure of the project

* **dicts**: Folder where custom dictionaries are saved
* **docs**: Some documentation about the project
* **icons**: Project icons for GitHub
* **samples**: Samples of hacked websites to test masc
* **signatures**: checksums and Yara rules to use with masc. If you have a new one, you can copy it here. Masc loads the entire folder every time it scans a website
* **CMS.py**: Abstract class to define and implement common behaviour for every website
* **Constants.py**: Some constants
* **Custom.py**: Specific class to implement custom website behaviour
* **Dictionary.py**: Some methods to manage custom dictionaries
* **Drupal.py**: Specific class to implement Drupal website behaviour
* **Joomla.py**: Specific class to implement Joomla website behaviour (currently it's ready but empty)
* **masc.conf**: Configuration file
* **masc.py**: the main script
* **MascEntry.py**: A class where a filesystem entry is defined
* **MascUtils.py**: Some static methods to perform some tasks
* **PrintUtils.py**: Some methods to print messages with different colors and manners
* **setup.py**: Setup file to package masc (pypi)
* **virustotal_test.py**: A script to test how integrate masc with virustotal. It works but this feature is not included yet
* **Wordpress.py**: Specific class to implement WordPress website behaviour

In addition, in some cases when you run masc, some folders and files may be created:

* **backups**: Directory where backups are stored
* **cache**: Directory when CMS clean installations are stored 
* **logs**: Directory when application logs are stored

