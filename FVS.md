In order to run our model, we had to accomplish several objectives using the USDA Forest Service Forest Vegetation Simulator (FVS). Our first step was to massage USDA Forest Service Forest Inventory and Analysis (FIA) data for New Jersey into a usable format for FVS. This involved pulling NJ FIA data from the most recent inventory cycle (2015-2019) and reformatting it based on forest type. We also chose specific years for future data projection (2021, 2025, 2030 & 2050), created a variety of management scenarios that we would like to see optimized, and developed a regeneration model for the state to capture future forest conditions more accurately. Finally, we collected the carbon table outputs from the projected cycles to incorporate as decision variable coefficients within the optimization model.

# Inputs

For optimization purposes, we simplify state FIA data. At a high level we do two things.

 - Make each forest type into its own stand. This allows our results to generalize for all acres of that forest type.
 - Stands that are too large (more than 3,000 trees) get split up into smaller stands.

This process of rebuilding the FIADB databases is done using the DBFixer program, located in [src/fvs/input](https://github.com/New-Jersey-Forest-Service/ForMOM/tree/main/src/fvs/input). As input it takes in an sql FIADB downloaded [straight from datamart](https://apps.fs.usda.gov/fia/datamart/datamart_sqlite.html) and will modify the file.

## Running DBRebuild

**Command Line**

To run the rebuilding program you need python 3.6 or a more recent version (development was done in 3.8).
Then download the two files DBRebuild_Main.py and DBRebuild_StandID.py, making sure they're in the same directory.
You can now run DBRebuild_Main.py with the following command

```bash
python3 DBRebuild_Main.py
```

**Anaconda**

If you cannot install native python on your system, Anaconda can provide a python runtime instead.
First, download the [Anaconda installer](https://www.anaconda.com/products/distribution). During installation there will be a screen
that asks if you want to install for the system (all users) or for just one user. 
Try selecting just one user if you have issues installing for the system.

After that, open up the anaconda prompt. When searching on windows it will show up as Anaconda3. You can verify that the prompt is
correct because typing python --version should give you python version 3.X. If it's some version of python2 you need to open the correct
prompt or download it.

Then, you can change directory and run with the following. You will need to replace 'C:\path to folder with files\' with the path
specific to your system.
```bash
cd C:\path to folder with files\
python3 DBRebuild_Main.py
```

## Example - New Jersey

In this example we'll build the config for processing the NJ database.

First, download the raw file. We fill in the DB_FILEPATH, DB_NAME, and INV_YEARS.
The split dict is a little complicated to explain succicently, so we'll build it up
through this example.

```python
# DBRebuild_Config.py
DB_FILEPATH = './FIADB_NJ.db' # <- Change this on your machine
DB_NAME = 'FIADB_NJ.db'
INV_YEARS = [2015, 2016, 2017, 2018, 2019, 2020]
COUNTY_SPLIT_DICT = { }
```
Right now, the split dict is empty and there's no splitting.
We get this output:
```
Checking for large stands
 > [[ Warning ]]
 >      Stand IDs 167 have 3000+ entries in FVS_TREEINIT_PLOT.
 >      Consider splitting up by county codes
 >
 > [[ Info ]]
 > County distribution for 167
 >    1 | 800
 >    5 | 1998
 >    7 | 86
 >   11 | 355
 >   15 | 125
 >   23 | 44
 >   25 | 153
 >   29 | 1604
 >  tot | 5165
 >
```
The forest type 167 has more than 5165 entries, and so will not be processed by FVS.
So, we split up 167 into two forest types, '167N' and '167S' for 167 north and 167 south.
For 167N, we want to use counties 23, 25, 29, 1 and for 167S we want to use counties
5, 7, 15, 11, 9. So, '167' is the base forest-type that gets split
```python
COUNTY_SPLIT_DICT = {
    '167': {}
}
```
and we'll split it into two sub forest-types
```python
COUNTY_SPLIT_DICT = {
    '167': {
        '167N': [],
        '167S': []
    }
}
```
and into each list, we put the counties we want
```python
COUNTY_SPLIT_DICT = {
    '167': {
        '167N': [23, 25, 29, 1],
        '167S': [5, 7, 15, 11, 9]
    }
}
```
Running this, it works. Note, we can name the forest types whatever we wanted, 
we can split more than 2 ways, and order doesn't matter.
For wyoming, this is an example COUNTY_SPLIT_DICT
```python
COUNTY_SPLIT_DICT = {
	'268': {
		'268A': [3, 7, 13, 19, 23, 25, 29],
		'268B': [33, 35, 39]
	},
	'266': {
		'266A': [1, 3, 7, 13, 19, 23],
		'266B': [29, 33, 35],
		'266C': [39]
	},
	'281': {
		'281A': [1, 3, 7, 13, 23],
		'281C': [29],
		'281B': [33, 35, 19],
		'281D': [39]
	}
}
```



# KCPs

Under Construction...

# Outputs

Under Construction...