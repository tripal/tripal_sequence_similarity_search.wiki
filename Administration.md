Thank you for using Tripal Sequence Similarity Search

### Requirements ###
This module has several requirements for you, as the site administrator, to fulfill.

The main requirement is [Tripal v3](https://tripal.info)

In addition to Tripal, this module relies on the [Tripal Remote Job](https://github.com/Ferrisx4/tripal_remote_job) module in order to spawn jobs to a remote machine in order to avoid running resource-intensive searches on your webserver. _If you do not have access to a remote machine, you may specify your webserver as the remote machine. See the documentation for Tripal Remote Job for more info_

On the remote machine, you also need to have Diamond and BLAST+ installed.
Current supported versions of each are as follows:
* [Diamond](https://github.com/bbuchfink/diamond) - 0.9.9
* [NCBI BLAST+](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/) - 2.7.1

The following programs are available:

`BLASTX  -> Nucleotide query vs Protein database -> Diamond`

`BLASTP  -> Protein query vs Protein database -> Diamond`

`BLASTN  -> Nucleotide query vs Nucleotide database -> BLAST`

`TBLASTN -> Protein query vs Nucleotide database -> BLAST`

### Installation ###

Once you have **Tripal** and **Tripal Remote Job** installed, and have [at least one remote machine](https://github.com/Ferrisx4/tripal_remote_job/wiki/Tripal-Remote-Job:-Getting-Started) created in Tripal Remote Job, you may install and enable this module.

1. Clone the repository into your modules folder
2. Either enable the module in your site's 'admin/modules' page or by issuing the drush command `drush pm-enable tripal_diamond`

Upon installation, the module will generate a few tables within your database to keep track of
* jobs
* database indexes
* database categories
* module settings

The module is designed to run with some default settings upon first installation but you may want to consider further configurations. These are available at yoursite.com/`admin/tripal/extension/diamond/config`

***Databases***

If you host Diamond or BLAST database indexes, you may add them here. The location refers to where on disk they are accessible on the remote machine. 

***Categories***

The module provides a default category 'Standard' for the databases that you want to make available to the user.
You may add more Categories, such as UniGene. Once enabled, these categories will be presented to the user at the job submit page `Diamond/submit`.

***Settings***

There are a few other settings that you may need to change in order for the module to perform correctly on your site. For instance, if you have multiple Remote Resources available via Tripal Remote Job, they will be listed here. You may also specify how many threads you will allow the Diamond or BLAST process to utilize.

If the Diamond or BLAST+ executables are not available to the remote user (configured within Tripal Remote Job), you may optionally specify where these exist on the remote resource.


