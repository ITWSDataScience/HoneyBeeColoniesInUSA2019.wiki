There are two main programs designed, developed, and used for the purpose of cleaning the datasets and analyzing the data.

# Data cleaning

This program serves as the filter to eliminate unwanted attributes while keeping the relevant schema useful for subsequent data analysis. The program is writen in Python and has an extensive use of Pandas module to aid in the input, re-arrangement of schema and output of CSV files. 

## Set up

The program is developed on **Linux Ubuntu 18.04** and Python3, but it could be easily transfered and interpreted on Windows machines as long as it runs on Python 3. Make sure you have `Pandas` and `PyYAML` modules installed. If not, please install it with `pip` utility. There is an [Installation tutorial](https://pandas.pydata.org/pandas-docs/stable/install.html) with easy to understand instructions for both MiniConda and PyPI users. The`PyYAML` installtion is more straightforward. Please refer to its [PyPI documentation](https://pypi.org/project/PyYAML/).

## Get your dataset files ready !

First, gather your raw datasets in any directory anywhere you like. For instance, put all the datasets under a folder called `datasets_to_work_on`. I have mine arranged as follows:

```
datasets_to_work_on
  |
  +- Bee_colony_.survey_data_by_state_1997_to_2017.csv
  +- High_Estimate_Agricultural_Pesticide_Use_by_Crop_Group_1992_to_2016.txt
  +- honeysprices_1998-2014.csv
```

Then, create the YAML files in which to specify which attributes are the ones to keep. For instance, for the `Bee_colony_.survey_data_by_state_1997_to_2017.csv`, I created my `bee_colony_survey_by_state.yaml`, in which I have the following attributes written in the form as indicated below:

```yaml
# This attribute list should be used with Bee_colony_.survey_data_by_state_1997_to_2017csv
- Year
- State
- Value
```

Note! The attributes must be listed with "-" otherwise the codes would not recognize it as a member of the list of attributes to be kept. Likewise, I added one YAML for each of the datasets that I will be using. 

The final directory arrangement would look somewhat like this:

```
datasets_to_work_on
  |
  +-- Bee_colony_.survey_data_by_state_1997_to_2017.csv
  +-- bee_colony_survey_by_state.yaml
  +-- High_Estimate_Agricultural_Pesticide_Use_by_Crop_Group_1992_to_2016.txt
  +-- high_estimate_agricultural_pesticide_used_by_crop_group.yaml
  +-- honeysprices_1998-2014.csv
  +-- honey_prices.yaml
```

At this point, the datasets are ready to be processed.

## How do you turn this on? :joy::joy::joy:

`cd` to the root directory of our project, **HoneyBeeColoniesInUSA2019**, and issue the command

```
python3 -m scripts/main.py <your_dataset_file.csv> <your_attribute_yaml_file.yaml> <from year> <to year>
```

Note, do not forget to provide the year range in which the data will be kept! In our case, the years are 1998 and 2014.

e.g.

```
python3 -m scripts/main.py Bee_colony_.survey_data_by_state_1997_to_2017.csv bee_colony_survey_by_state.yaml 1998 2014
```

The program will save the cleaned dataset in a new CSV file of the same name as the input file, plus a ".cleaned_dataset.csv" under the same directory as the original file.

So, the final file directory would look like:

```
datasets_to_work_on
  |
  +-- Bee_colony_.survey_data_by_state_1997_to_2017.csv
  +-- Bee_colony_.survey_data_by_state_1997_to_2017.csv.cleaned_dataset.csv
  +-- bee_colony_survey_by_state.yaml
  +-- High_Estimate_Agricultural_Pesticide_Use_by_Crop_Group_1992_to_2016.txt
  +-- High_Estimate_Agricultural_Pesticide_Use_by_Crop_Group_1992_to_2016.txt.cleaned_dataset.csv
  +-- high_estimate_agricultural_pesticide_used_by_crop_group.yaml
  +-- honeysprices_1998-2014.csv
  +-- honeysprices_1998-2014.csv.cleaned_dataset.csv
  +-- honey_prices.yaml
```

At this point, you are all set!

## The program architecture

The design principle of the program is to be somewhat user-friendly and as decoupling and extensible as possible on the devlopment side. The program adopts the **abstract factory** and **facade** pattern to achieve the mentioned goals. Fig. 1 indicates the dependency relationship of different classes invovled in the process.

![data cleaner class diagram](media/data_cleaner_class_diagram.png)

Fig. 1 The class diagram of the dataset cleaner program.

# Exploration and Analysis

The software is used to analyze datasets and compute statistical tendencies within the different attributes. The program is written in R language and is versatile both in data exploration as well as data visualization.

# The storage files

Despite the received datasets are stored in their majority in CSV files, and one in TXT file, all the intermediary files are in CSV formats to stored cleaned datasets and inputed for further analysis.