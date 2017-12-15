# How to use masc

This document explains how to use _masc_ in different ways.

## What is masc?

masc is a command line program to scan (and to clean up in some cases) malware and suspect content in websites. It also perform some cleaning up operations in specific websites like WordPress.

## How to get help

You can execute _masc_ specifying the -h option to get some help:
```bash
santi@zenbook:$ ./masc.py -h

masc 0.2.2 (http://github.com/sfaci/masc)
usage: masc.py [-h] [--add-file FILENAME] [--add-word STRING] [--clean-cache]
               [--clean-site] [--list-backups] [--make-backup] [--monitor]
               [--name NAME] [--path PATH] [--rollback] [--scan]
               [--site-type {wordpress,drupal,custom}]

optional arguments:
  -h, --help            show this help message and exit
  --add-file FILENAME   Add a suspect file to the dictionary
  --add-word STRING     Add a suspect content to the dictionary
  --clean-cache         Clean masc cache (cache and logs files, NO backups)
  --clean-site          Clean up the site to hide information to attackers
  --list-backups        List local backups
  --make-backup         Create a local backup of the current installation
  --monitor             Monitor site to detect changes
  --name NAME           Name assigned to the scanned installation
  --path PATH           Website installation path
  --rollback            Restore a local backup
  --scan                Scan website for malware
  --site-type {wordpress,drupal,custom}
                        which type of web you want to scan:: wordpress,
                        joomla, drupal or magento
```

## CMS Support

At this moment _masc_ offers support for generic websites for malware scanning and it can perform several cleaning up operations for WordPress and an early support for Drupal.

## How to scan a website

If you want to scan your website (it doesn't matter its type) you have to pass which kind of website you have (with the --site-type option) and the path where it is installed (with the --scan option). If your website is not any of the specific CMS that _masc_ support, you can choose _custom_ site type.

For instance, you can perform a scan operation over a custom website: 

```bash
santi@zenbook:$ ./masc.py --site-type custom --path /var/www/custom_site --scan


masc 0.2.2 (http://github.com/sfaci/masc)
Loading dictionaries and signatures. . . 
Loading malware signature files |################################| 100%
Loaded 528746 malware signatures
Loading YARA rules . . . |################################| 100%
Loaded 717 YARA rules
done.
Loading web site . . . 
done.
Making a backup  . . .
done.
Scanning your website (Using ClamAV engine) |
Malware were found. Listing files . . .
	/var/www/drupal/classic/cmdasp.asp: DodgyStrings
	/var/www/drupal/classic/cmdasp.asp: aspfile1
	/var/www/drupal/classic/cmdasp.asp: aspfile1
	/var/www/drupal/classic/cmdasp.asp: webshell asp cmd
	/var/www/drupal/classic/cmdasp.asp: webshell ASP cmd
	/var/www/drupal/classic/cmdasp.asp: webshell asp cmdasp
	/var/www/drupal/classic/cmdasp.asp: php backdoor php
	/var/www/drupal/classic/cmdasp.asp: CmdAsp asp
done.
```
Now, because it's a custom website, you have to delete manually these files.
If you have an specific website and _masc_ support it for cleaning up operation, see next section. 

## How to scan and clean up a website

In the case you want to scan and clean up a specific site (at this moment this operation is only available for WordPress), you must specifiy --name (and provide a name for your website) and --clean-up options

```bash
santi@zenbook:$ ./masc.py --site-type wordpress --scan /var/www/html --name mysite.com --clean-up

masc 0.1 (http://github.com/sfaci/masc)
Loading dictionaries and signatures. . . 
Loaded 528746 malware signatures
Loaded 715 YARA rules
done.
Loading web site . . . 
done.
Let's search for malware and suspect files. Then, let's compare results with a clean installation
Searching for malware . . .
Searching for suspect files . . .
Comparing with a clean installation . . .
No malware/suspect files were found. Congratulations! Your website seems to be clear
Cleaning site . . .
done.
```
Now, you can check a log file in _logs_ directory in a file like this: _wordpress-mysite.com-{%date}.log. Also, because a clean up operation has been performed, _masc_ has created a backup for your site in _backups_ directory with the name _wordpress\_mysite.com_

## How to create a backup

_Coming soon . . ._

## How to list the backups

You can list all the backups providing the --list-backups option:

```bash
santi@zenbook:$ ./masc.py --list-backups

masc 0.1 (http://github.com/sfaci/masc)
Listing local backups . . .
	ahoramismo : wordpress installation (02-12-2017 03:33)
	sabado : wordpress installation (02-12-2017 11:17)
	sabado.com : wordpress installation (02-12-2017 11:20)
done.
```

## How to restore a website

If you want to restore a website, you have to include the _--rollback_ option with the path, type and name of the website you want to restore. The name of the website must be the same as you provide when the backup was create (directly o automatically when you clean your website).

Notice that you can list all the backups with the _--list-backups-- options such as you can see in the previous section in this page.

```
santi@zenbook:~/Projects/masc$ ./masc.py --rollback --path /var/www/wordpress/ --site-type wordpress --name sabado.com

masc 0.2.2 (http://github.com/sfaci/masc)
Restoring backup . . .
done.
```

## How to monitor a website

_Coming soon . . ._
