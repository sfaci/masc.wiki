# How to use masc

This document explains how to use _masc_ in different ways.

## What is masc?

masc is a command line program to scan (and to clean up in some cases) malware and suspect content in websites. It also perform some cleaning up operations in specific websites like WordPress.

## How to get help

You can execute _masc_ specifying the -h option to get some help:
```bash
santi@zenbook:$ ./masc.py -h

masc 0.1 (http://github.com/sfaci/masc)
usage: masc.py [-h] [--site-type {wordpress,drupal,joomla,magento}]
               [--scan PATH] [--name NAME] [--list-backups]
               [--add-file FILENAME] [--add-word STRING] [--clean-up]

optional arguments:
  -h, --help            show this help message and exit
  --site-type {wordpress,drupal,custom}
                        which type of web you want to scan:: wordpress,
                        joomla, drupal or magento
  --scan PATH           Scan an installation at the given PATH
  --name NAME           Name assigned to the scanned installation
  --list-backups        List local backups
  --add-file FILENAME   Add a suspect file to the dictionary
  --add-word STRING     Add a suspect content to the dictionary
  --clean-up            Clean up the site to hide information to attackers
```

## CMS Support

At this moment _masc_ offers support for generic websites for malware scanning and it can perform several cleaning up operations for WordPress and an early support for Drupal.

## How to scan any website

If you want to scan your website (it doesn't matter its type) you have to pass which kind of website you have (with the --site-type option) and the path where it is installed (with the --scan option). If your website is not any of the specific CMS that _masc_ support, you can choose _custom_ site type.

For instance, you can perform a scan operation over a custom website: 

```bash
santi@zenbook:$ ./masc.py --site-type custom --scan /var/www/custom_site

masc 0.1 (http://github.com/sfaci/masc)
Loading dictionaries and signatures. . . 
Loaded 528746 malware signatures
Loaded 715 YARA rules
done.
Loading web site . . . 
done.
Searching for malware . . .
Malware were found. Listing files . . .
	/var/www/custom_site/classic/cmdasp.asp: DodgyStrings
	/var/www/custom_site/classic/cmdasp.asp: aspfile1
	/var/www/custom_site/classic/sosyete.php: DodgyStrings
	/var/www/custom_site/classic/sosyete.php: WebShell  CrystalShell v 1 sosyete stres
	/var/www/custom_site/classic/sosyete.php: WebShell  CrystalShell v 1 sosyete stres
	/var/www/custom_site/classic/ajaxshell.php: DodgyStrings
	/var/www/custom_site/classic/ajaxshell.php: Websites
done.
```
Now, because it's a custom website, you have to delete manually these files.
If you have an specific website and _masc_ support it for cleaning up operation, see next section. 

## How to scan and clean up a site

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

## How to restore my website

_Coming soon . . ._

## How to 
