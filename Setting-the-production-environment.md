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

**Ask for the DB password to the PADME Offline Software Manager or to the LNF Computing Services.**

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


