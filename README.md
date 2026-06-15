# SurrogateToolsDB at TACC
how to setup SurrogateToolDB at UT Austin

Tasks:
1. conda environment
2. apptainer for postgis server
3. utility scripts
4. test drive with quickstart
5. work on real application

## 1. Download SurrogateToolsDB

```bash
cd $WORK/sa   # say i put all my work here
cd $WORK/sa
wget https://github.com/CEMPD/SurrogateToolsDB/archive/v1.3.zip  # or appropriate url to get the latest SurrogateToolsDB
unzip v1.3.zip
```

The above creates `$WORK/sa/SurrogateToolsDB-1.3/` with all the stuff in.

## 2. Conda environment with gdal and psql

Create an conda environment and install three packages

```bash
conda create gdal
conda activate gdal
conda install -c conda-forge gdal libgdal-pg postgresql
```

`gdal` package provides `ogr2ogr` gdal tool (among others) needed for SurrogateToolsDB.  `libgdal-pg` makes the gdal tool above to work with PostGIS server, which SurrogateToolsDB uses to host the data.  `postgresql` lets SurrogateToolsDB tools to use `psql`  

## 3. Apptainer for postgis server

Easiest way to use your own PostgreSQL/PostGIS server on TACC's machine would be to use `apptainer`.

```bash
mkdir $WORK/sa/postgis/postgis_17-3.5
cd $WORK/sa/postgis/postgis_17-3.5
module load tacc-apptainer
apptainer pull docker://postgis/postgis:17-3.5
```

This creates a file `$WORK/sa/postgis/postgis_17-3.5/postgis_17-3.5.sif`, which is an apptainer container hosting postgis database.

## 4. Utility scripts to interact with postgis
* pg_env.sh
* pg_run.sh
* pg_psql.sh
* pg_bash.sh

## 5. Test drive with Quick Start package

```bash
cd $WORK/sa/SurrogateToolsDB-1.3

```

## 6. Your application