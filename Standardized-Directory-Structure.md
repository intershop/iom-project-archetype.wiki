# Introduction

IOM projects need to have a standardized project layout in order to be able to extend the standard IOM Docker images in
a generic way. IOM projects, derived from *IOM Project Archetype*, have to follow the rules, described in this document.

# SQL Configuration
## Overview

SQL configuration of projects is always a mixture of configuration of IOM standard features and project-specific database
artifacts.

SQL scripts are used to:

* Create new database objects, including stored procedures,
* Fill some core tables with required data,
* Fill business configuration tables with data,
* Possibly duplicate custom enumeration values definition from Java to the database to handle a chicken-egg problem,
* Modify existing objects and data during version upgrades.

The database objects and data required by the IOM core product and their possible modifications are provided by the standard
IOM product in the form of an initial dump and SQL scripts. These core SQL scripts are always performed prior to the
project-specific scripts, during project setup or version upgrades.

Table definitions and database functions provided for configuration of IOM can be considered as APIs that may change between
core IOM Versions. The project-specific SQL scripts may rely on these APIs and must therefore be kept up to date during IOM
version upgrades.

### Project-Specific SQL Scripts

Database initialization and configuration of project-specific customizations must be implemented with a set of SQL scripts
organized in a given directory structure (see below). These scripts will always be performed after the scripts of the IOM
core product.

> **Note:** The project-specific database objects are not created during DB-initialization of the product. These object
  definition will also not be migrated by the IOM standard product. The project has to care for migration by itself.

It's essential that SQL scripts are following these rules:

* All scripts must be [idempotent](https://en.wikipedia.org/wiki/Idempotence#Computer_science_meaning): The SQL code has
  to produce exactly the same result when running again.
* Moreover, the scripts may contain tests to check if a data migration step was already performed in order
  to avoid repeated data updates, which can be time consuming and generate unnecessary table and index bloat.

## sql-config Directory Structure

The sql-config directory is split into three main sub-directories.

**directory structure of sql-configuration**

    src/sql-config/
    ├── dbinit/
    │   ├── 001_....sql
    │   └── <N>_*.sql
    ├── dbmigrate/
    │   ├── 001_....sql
    │   └── <N>_*.sql
    └── config/
        ├── base/
        │   ├── 001_....sql
        │   ├── 003_....sql
        │   └── <N>_*.sql
        └── env/
            ├── <env-name 1>/
            │   ├── 002_....sql
            │   └── <N>_*.sql
            ├── <env-name 2>/
            │    └── ...
            └── ...

dbinit

* SQL scripts to create database objects required by project-specific customizations
* SQL scripts to fill tables with initial data

dbmigrate

* SQL scripts to modify project-specific database objects
* SQL scripts to modify or delete some project data (except configurations)

> **Note:** The two folders *dbinit* and *dbmigrate* are meant to organize the scripts according to their
  content. Always both of them will be executed, so you could decide to use only one of them.

config

* SQL scripts to fill project-specific tables created before
* SQL scripts to fill standard (core) tables with the project business configuration
* Provides support for environment-specific configurations (e.g. production, integration test, development,
  etc.). Scripts in base sub-directory are always executed, whereas scripts located in one of the env
  sub-directories are executed only when the environment setting of the current installation matches the
  directory name found in the env sub-directory.

### Order of Execution

The content of *dbinit*, *dbmigrate* and *config* are executed one after another, in this order.

All SQL scripts must have a numerical prefix. This prefix defines the order of execution within one of the
three main folders starting with the lowest number. Within *config*, only the numerical prefix is used to
determine the execution order. The location within the sub folders *base* or *env/<env-name>* does not matter.

### Error Handling

Each script will be processed by a separate call to the Postgres SQL client *psql*. In case of an error, the
container (IOM project-image) will fail and Kubernetes will restart the pod until the init container succeeds
or the timeout is passed. Only the changes performed by the current script will be rolled back. Modifications
done by the previous scripts remain.

## Synchronization of Java Enums

Most IOM Java Enums (or IOM Specific "extensible Enum") exist as database tables, too, and many SQL scripts need
to refer to some of them. There is a process during the application startup that takes care of the synchronization.

This causes a chicken or the egg dilemma as the SQL scripts must run prior to the application start during setup or
upgrade processes. To solve it, such new Enum values have to be added by script as well, either in the folder *dbinit*
or *dbmigrate* to register them within the database prior to the application start and make them available for
following SQL scripts.

## Development Scope

[IOM Development Environment (devenv-4-iom)](https://github.com/intershop/devenv-4-iom) provides a process which is
able to execute sql-scripts from a directory matching the structure described above. For testing of single aspects of
SQL configuration it is also possible to execute single SQL scripts.

## Runtime Scope

During runtime, the SQL configuration to be executed is selected by the Helm parameter *project.envName*, see
[IOM Helm Charts](https://github.com/intershop/helm-charts/tree/main/charts/iom).

# Mail Templates

## Overview

Mails can be customized by projects by adding new mail templates, mail images, etc. or by overwriting existing ones.

## Directory Structure

**directory structure of mail templates**

    src/mail-templates/
    ├── mails_customers/
    │   └── ...
    └── mails_operations/
        └── ...
    
Mail templates belonging to a project, have to be placed into the directory *src/mail-templates*.

All sub-directories and files located in *mail-templates* will be copied to the directory *$OMS_VAR/templates* within the
IOM project image. Therefore you have to use the directory structure as used in *$OMS_VAR/templates* too. For more
information see sections *Default E-mail templates and custom templates* in
[Reference - IOM Customer Emails](https://support.intershop.com/kb/2Z8778).
Also see [Concept - IOM Customer E-Mails](https://support.intershop.com/kb/2X8913).

There is no support for environment specific mail templates.

## Development Scope

When using the [IOM Development Environment (devenv-4-iom)]((https://github.com/intershop/devenv-4-iom), a script is
provided, which is able to roll out custom mail templates into the development environment. 

# XSL Templates

## Overview

Documents can be customized by projects by adding new XSL templates or by overwriting existing ones.

## Directory Structure

directory structure of mail templates

    src/xsl-templates/
    ├── configuration/
    │   └── ...
    ├── shop_default/
    │   └── ...
    ├── utils/
    │   └── ...
    └── ...

XSL templates belonging to a project have to be placed into directory xsl-templates within the project sources.

All sub-directories and files located in xsl-templates will be copied to directory $OMS_VAR/xslt of the 
IOM project-image. Therefore, you have to use the directory structure as used in $OMS_VAR/xslt too. 
For more information see [Reference - IOM Customer E-mails 3.0](https://intershop.atlassian.net/wiki/spaces/ENFDEVDOC/pages/1839341012/Overview+-+IOM+Document+Creation).

There is no support for environment-specific xsl templates.

## Development Scope

When using [IOM Development Environment (devenv-4-iom)](https://github.com/intershop/devenv-4-iom/tree/main), a 
script is provided, which rolls out custom XSL templates into a running IOM Development system.

