Here we discuss how to actually run a linear optimization model. Note, linear optimization models are defined purely mathematically,
so this process can be used for an arbitrary linear programming problem - not just forestry or carbon related.
This entire pipeline is split into two steps. It starts with two .csv files, one file containing the objective function and another
containing constraints. Then (1) the .csv to .dat converter parses, does some linting, and creates a .dat file. This .dat file (2) is
fed the pyomo optimizer, and you get output.

**Dependencies**

- *Python Packages*: attrs, pyomo
- *System*: GLPK

Make sure you are using python3, this will fail in python2.

![CSVDat_Flowchart](https://user-images.githubusercontent.com/49537988/163096991-fc8467e5-7713-486b-bb40-7beb5b9c4b65.png)

Note the .csv to .dat converter is done because we found it easier to specify problems in .csv format. Pyomo reads models from the 
AMPL standard .dat format, and you can feed your own .dat files in, just use some converted .dat files as an example. Note though,
the converter does do some basic linting, so there is some value to using it.

> ## Example Word Problem

It would be highly illustrative to translate an actual word problem into the desired format. Let us take the following:

> An ice cream stand sells three flavors: caramel, vanilla, and chocolate. The profit made from each is
> $4, $3, and $5. However, storage space is limited to a total of 1000 cm^3. The ingredients for one caramel
> take 20 cm^3, 10 cm^3 for vanilla, and 30 cm^3 for chocolate. From historical data, we know that people
> will buy at least 8 of each kind in a day.

From this problem, we have three decision variables - number of each ice cream flavor to have. This gives us three
decision variables:

 - amnt_caramel
 - amnt_vanilla
 - amnt_chocolate

Then the objective function, profit, is given by:

- Profit = amnt_caramel * 4 + amnt_vanilla * 3 + amnt_chocolate * 5

This is enough to create the objective csv file. The top row is a header row, the first column contains the variable
names, and the second column contains variable coefficients. In this example, it would look like this:

![CSVDat_Obj](https://user-images.githubusercontent.com/49537988/163099941-499371bf-6013-4f90-95a6-9bbee7892311.png)

We also have a couple constraints. First off, it's impossible to have negative of any amnt.

 - amnt_caramel >= 0
 - amnt_vanilla >= 0
 - amnt_chocolate >= 0

Then, we are limited by storage

 - amnt_caramel * 20 + amnt_vanilla * 10 + amnt_chocolate * 30 <= 1000

Lastly, we want to have at least the minimum of each kind for a day

 - amnt_caramel >= 8
 - amnt_vanilla >= 8
 - amnt_chocolate >= 8

These constraints are also just variables times coefficients, and we can put these coefficients into a matrix. In the constraint
csv file, the top row must contain the variable names, 'operator', and the coefficient, named 'rtSide'. Then the first column must contain
constraint names, and the rest of the rows contain the coefficients. Note that three constraint types are supported: ge (>=), le (<=), and eq (=).

![CSVDat_Consts](https://user-images.githubusercontent.com/49537988/163101133-09981293-a96e-4303-b4b9-2a9594efcfd5.png)

> ## Running Everything

If you choose to clone / download the repository and run it locally, the two steps in the flowchart are just python files which
can be executed with the python3 command. The scripts will prompt you for filepaths, and that's it.

You may also run this in a Jupyter notebook / Google Colab by running the .ipynb files.

> ## Issues

Note, if the model is under constrained, then the objective function is unbounded and pyomo does not produce output. If you are running into
issues with the pyomo step, try placing upper bounds on all variables, by default they are all already bounded from below at 0.
