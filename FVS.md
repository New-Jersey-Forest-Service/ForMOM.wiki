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

If you cannot install python on your system, Anaconda can provide a python runtime while not requiring admin privileges
for installation. It is also likely preferred if you are doing scientific computing (Spyder).
First, download the [Anaconda installer](https://www.anaconda.com/products/distribution). During installation there will be a screen
that asks if you want to install for the system (all users) or for just one user. Select one user and you shouldn't need admin privileges.

After that, open up the anaconda prompt. When searching on windows it will show up as Anaconda3. You can verify that the prompt is
correct because typing python --version should give you python version 3.X. If it's some version of python2 you need to open the correct
prompt or download it.

Then, you can change directory and run with the following. You will need to replace 'C:\path to folder with files\' with the path
specific to your system.
```bash
cd C:\path to folder with files\
python3 DBRebuild_Main.py
```

## Configuring DBRebuild

To run the program for your state, you will need to configure it. If you open up DBRebuild_Main.py, near the top of the program
there are 4 variables define
```python
# State Specific Configuration
DB_FILEPATH = './FIADB_NJ.db'
DB_NAME = 'FIADB_NJ.db'
INV_YEARS = [ ... ]
COUNTY_SPLIT_DICT = {
   ....
}
```
These variables are the config, and tell the program where to look for the database and how to process it. Here's what to put into them
 - **DB_FILEPATH** - The path to the database. If you put the database in the same folder you run the script from, you can call it './INSERT_NAME.db', where the './' at the beginning tells python to look for it where you're running from.
 - **DB_NAME** - If you downloaded straight from FIADB, this should just the name of the file
 - **INV_YEARS** - Comma separated list of years you would like to process
 - **COUNTY_SPLIT_DICT** - This specifies how to split the forest types, useful if any get too large. If you do not want any splitting,
   set this variable equal to {} with "COUNTY_SPLIT_DICT = {}".

For example, this is the configuration we used for New Jersey (a/o Jul 2022)
```python3
DB_FILEPATH = './FIADB_NJ.db'
DB_NAME = 'FIADB_NJ.db'
INV_YEARS = [2015, 2016, 2017, 2018, 2019, 2020]
COUNTY_SPLIT_DICT = {
	'167': {
		'167N': [23, 25, 29, 1],
		'167S': [5, 7, 15, 11, 9]
	}
}
```
This means we processed the years 2015 - 2020, and we split forest type 167 (pitch pine) into two sub-types, 167N and 167S.
Whenever the program found a plot in the pitch pine forest type, it would check the county. If it was in counties 23, 25, 29, 
or 1, it would relabel it to 167N. Here, 167N = 167 North, and so the county codes are for northern counties.

To figure out these county splits, you can just run the program on the raw database without any splits. 
It's recommended to create a copy of the original
download because running the program will mess up the database you give it. Doing this for New Jersey will generate the following
message at the end.
```
Checking for large stands
 > [[ Warning ]]
 > 	Stand IDs 167 have 3000+ entries in FVS_TREEINIT_PLOT.
 > 	Consider splitting up by county codes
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
The program will automatically tell you if any forest types are too big, and give you the breakdown by counties. From there you need
to figure out how to split them so that each split has less than 3000 entries. For example, this is a split dict that worked for Wyoming
```python3
# WARNING: This split was made with no regard
#  to count locations and by a non-forester.
#  It was helpful for testing the software, but
#  should (probably) not be used for actual FVS runs
COUNTY_SPLIT_DICT = {
	'266': {
		'266A': [1, 3, 7, 13, 19, 23],
		'266B': [29, 33, 35],
		'266C': [39]
	},
	'268': {
		'268A': [3, 7, 13, 19, 23, 25, 29],
		'268B': [33, 35, 39]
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