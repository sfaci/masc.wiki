# Tutorial

This document explains how to use _masc_ in different ways.
masc is a command line program with different options:
'''bash
usage: masc.py [-h] [--site-type {wordpress,drupal,joomla,magento}]
               [--scan PATH] [--name NAME] [--list-backups]
               [--add-file FILENAME] [--add-word STRING] [--clean-up]

optional arguments:
  -h, --help            show this help message and exit
  --site-type {wordpress,drupal,joomla,magento}
                        which type of web you want to scan:: wordpress,
                        joomla, drupal or magento
  --scan PATH           Scan an installation at the given PATH
  --name NAME           Name assigned to the scanned installation
  --list-backups        List local backups
  --add-file FILENAME   Add a suspect file to the dictionary
  --add-word STRING     Add a suspect content to the dictionary
  --clean-up            Clean up the site to hide information to attackers
'''