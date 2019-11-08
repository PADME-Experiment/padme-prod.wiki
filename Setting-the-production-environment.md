These are the steps set up the PADME production environment for both Reconstruction and MC production.

### Database access

The production system is based on a MySQL database which is currently hosted by the central DB service at the INFN Frascati National Laboratory.

All production software accesses this DB using environment variables which must be set as follows:

```
export PADME_MCDB_HOST=percona.lnf.infn.it
export PADME_MCDB_PORT=3306
export PADME_MCDB_USER=padmeMCDB
export PADME_MCDB_PASSWD=<password>
export PADME_MCDB_NAME=PadmeMCDB
```

Ask for the DB password to the PADME Offline Software Manager or to the LNF Computing Services.

If you are setting up a system at a different site, make sure a reliable MySQL server is available and create there the PadmeMCDB database using the schema found in `padme-prod/PadmeProd/db/PadmeMCDB_schema.sql` (see below for padme-prod software retrieval). Then change the environment variables above to the new DB access information.

### Production software setup

Choose the production top directory (any name will do) and download there the `padme-prod` software. Also create there a subdirectory named `prod` to host all log files. It is useful to create here links to the main production scripts.

```
[leonardi@padmeui ~]$ mkdir production
[leonardi@padmeui ~]$ cd production
[leonardi@padmeui production]$ git clone https://github.com/PADME-Experiment/padme-prod
[leonardi@padmeui production]$ mkdir prod
[leonardi@padmeui production]$ ln -s padme-prod/PadmeProd/code/PadmeMCProd.py PadmeMCProd
[leonardi@padmeui production]$ ln -s padme-prod/PadmeProd/code/PadmeRecoProd.py PadmeRecoProd
[leonardi@padmeui production]$ ln -s padme-prod/PadmeProd/code/PadmeRecoSubmit.py PadmeRecoSubmit
```

### PadmeMCProd

The PadmeMCProd script handles productions of simulated events using the PadmeMC software which must be installed on CVMFS. See [[Installing PadmeMC on CVMFS]] for instructions on how to do this.

The syntax to use this script is:

```
PadmeMCProd -n <prod_name> -j <number_of_jobs> [-v <padmemc_version>] [-c <config_file>] [-s <submission_site>] [-C <CE_node> [-P <CE_port>] -Q <CE_queue>] [-d <storage_site>] [-D <description>] [-U <user>] [-N <events>] [-h]
  -n <prod_name>        Name for the production
  -j <number_of_jobs>   Number of production jobs to submit. Must be >0 and <=1000
  -v <version>          Version of PadmeMC to use for production. Must be installed on CVMFS. Default: develop
  -c <config_file>      Configuration file to use. Default: cfg/<prod_name>.cfg
  -s <submission_site>  Site to be used for job submission. Allowed: LNF,SOFIA,CNAF. Default: LNF
  -C <CE_node>          CE node to be used for job submission. If defined, <submission_site> will not be used
  -P <CE_port>          CE port. Default: 8443
  -Q <CE_queue>         CE queue to use for submission. This parameter is mandatory if -C is specified
  -d <storage_site>     Site where the jobs output will be stored. Allowed: LNF,CNAF. Default: CNAF
  -p <proxy>            Long lived proxy file to use for this production. If not defined it will be created.
  -D <description>      Production description (to be stored in the DB). 'TEST' if not given.
  -U <user>             Name of user who requested the production (to be stored in the DB). 'Unknown' if not given.
  -N <events>           Total number of events requested by user (to be stored in the DB). 0 if not given.
  -V                    Enable debug mode. Can be repeated to increase verbosity
```

### PadmeRecoProd

The PadmeRecoProd script handles the reconstruction of all rawdata from a single run of the PADME experiment using the PadmeReco software which must be installed on CVMFS. See [[Installing PadmeReco on CVMFS]] for instructions on how to do this.

The syntax to use this script is:

```
PadmeRecoProd -r <run_name> [-y <year>] [-j <files_per_job>] [-v <version>] [-n <prod_name>] [-s <submission_site>] [-C <CE_node> [-P <CE_port>] -Q <CE_queue>] [-d <storage_site>] [-p <proxy>] [-D <description>] [-V] [-h]
  -r <run_name>         name of the run to process
  -y <year>                     year of run. N.B. used only if run name is not self-documenting
  -v <version>          version of PadmeReco to use for production. Must be installed on CVMFS. Default: develop
  -n <prod_name>        name for the production. Default: <run_name>_<version>
  -j <files_per_job>    number of rawdata files to be reconstructed by each job. Default: 100
  -s <submission_site>  site to be used for job submission. Allowed: LNF,SOFIA,CNAF. Default: LNF
  -S <source_uri>       URI to use to get list of files to process
  -C <CE_node>          CE node to be used for job submission. If defined, <submission_site> will not be used
  -P <CE_port>          CE port. Default: 8443
  -Q <CE_queue>         CE queue to use for submission. This parameter is mandatory if -C is specified
  -d <storage_site>     site where the jobs output will be stored. Allowed: LNF,CNAF. Default: LNF
  -p <proxy>            Long lived proxy file to use for this production. If not defined it will be created.
  -D <description>      Production description (to be stored in the DB). 'TEST' if not given.
  -V                    enable debug mode. Can be repeated to increase verbosity
```


