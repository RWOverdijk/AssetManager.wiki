This quick start aims at giving you an idea of what the asset manager is capable of.

***

### Let's get started
We will use a standard [ZF2 skeleton application](https://github.com/zendframework/ZendSkeletonApplication) and [Composer](http://getcomposer.org/):

```
~$ git clone git://github.com/zendframework/ZendSkeletonApplication.git
Cloning into 'ZendSkeletonApplication'...
 
~$ cd ZendSkeletonApplication
 
~$ ./composer.phar install
Loading composer repositories with package information
Installing dependencies
  - Installing zendframework/zendframework (2.0.0)
    Downloading: 100%
 
~$ ./composer.phar require rwoverdijk/assetmanager
Please provide a version constraint for the rwoverdijk/assetmanager requirement: *
composer.json has been updated
Loading composer repositories with package information
Updating dependencies
  - Installing kriswallsmith/assetic (v1.0.4)
    Downloading: 100%
 
  - Installing rwoverdijk/assetmanager (1.0.0)
    Downloading: 100%
 
Writing lock file
Generating autoload files
```