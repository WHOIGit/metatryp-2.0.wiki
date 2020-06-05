# METATRYP v. 2.0 Documentation
These tools are intended to help researchers answer questions about proteomics data. Written in Python 3.6 on a Unix operating system (linux/macOS).

The METATRYP software consists of:
1. a database, stored in a standalone postgreSQL database.
2. python libraries, for processing, ingesting, and analyzing data. 
3. command-line scripts, to act as interfaces to the python libraries and the database.

***

* [Overview](https://github.com/WHOIGit/metatryp-2.0/wiki/Overview)
* [Installation Instructions](https://github.com/WHOIGit/metatryp-2.0/wiki/Installation-Instructions)
    * [Download](https://github.com/WHOIGit/metatryp-2.0/wiki/Installation-Instructions#1-download-this-repository)
    * [Create virtual environment](https://github.com/WHOIGit/metatryp-2.0/wiki/Installation-Instructions#2-create-a-virtual-environment)
     [Setup PostgreSQL database](https://github.com/WHOIGit/metatryp-2.0/wiki/Installation-Instructions#3-setup-postgresql-to-build-database-from-scratch)
    * [Add METATRYP Schema to empty database](https://github.com/WHOIGit/metatryp-2.0/wiki/Installation-Instructions#4-add-metatryp--schema-to-the-empty-database)
    * [Run tests](https://github.com/WHOIGit/metatryp-2.0/wiki/Installation-Instructions#5-run-tests)
* [Quick Usage Guide](https://github.com/WHOIGit/metatryp-2.0/wiki/Quick-Usage-Guide)
    * [Digest and ingest data](https://github.com/WHOIGit/metatryp-2.0/wiki/Quick-Usage-Guide#1-digest-and-ingest-data)
    * [Query a data category for a peptide](https://github.com/WHOIGit/metatryp-2.0/wiki/Quick-Usage-Guide#2-query-a-data-category-for-a-peptide)
    * [List taxa ids](https://github.com/WHOIGit/metatryp-2.0/wiki/Quick-Usage-Guide#3-list-the-taxon-ids)
    * [Generate redundancy tables](https://github.com/WHOIGit/metatryp-2.0/wiki/Quick-Usage-Guide#4-generate-redundancy-tables)
    * [Remove taxa from database](https://github.com/WHOIGit/metatryp-2.0/wiki/Quick-Usage-Guide#5-remove-taxa-from-the-database)
* [Tutorial](https://github.com/WHOIGit/metatryp-2.0/wiki/Tutorial)
    * [Taxa in Example Database](https://github.com/WHOIGit/metatryp-2.0/wiki/Tutorial/_edit#taxa-in-database)
* [Database Schema](https://github.com/WHOIGit/metatryp-2.0/wiki/Database-Schema)
* [Directly query database via postgreSQL](https://github.com/WHOIGit/metatryp-2.0/wiki/SQL-Query-Examples)
