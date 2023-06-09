## Overview
Simple machine learning projects

## Linear Regression
Given some data from StarCraft players, linear regression was performed to predict the player's action latency
```python
import sys
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

if len(sys.argv) != 3:
    print("Invalid usage!! Run using 'python3 mypredict.py Gamer.csv NewUnlabeledData.csv'")
    sys.exit(-1)

# Read train data
trainDF = pd.read_csv(sys.argv[1])
dfTitle = list(trainDF.columns.values)
dfTitle.remove("ActionLatency")
dfTitle.remove("LeagueIndex")

# Remove outliers using IQR (Interquartile range)
for col in dfTitle:
    q75, q25 = np.percentile(trainDF.loc[:,col], [75,25])
    iqr = q75 - q25
    max = q75 + 1.5 * iqr
    min = q25 - 1.5 * iqr
    trainDF.loc[trainDF[col] < min,col] = np.nan
    trainDF.loc[trainDF[col] > max,col] = np.nan
trainDF.dropna(axis=0, inplace=True)

# Columns picked after seeing correlation 
desiredFeatures = ["APM", "GapBetweenPACs", "NumberOfPACs", "LeagueIndex", "SelectByHotkeys", "AssignToHotkeys", "TotalMapExplored", "WorkersMade", "UniqueHotkeys", "TotalHours", "UniqueUnitsMade", "MinimapRightClicks", "MinimapAttacks", "ComplexUnitsMade", "ComplexAbilitiesUsed", "ActionsInPAC", "HoursPerWeek"]
x = trainDF[desiredFeatures]
y = trainDF["ActionLatency"]

# Split data
# random_state is like seed
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=69)

# Create model
model = LinearRegression()
model.fit(x_train, y_train)
y_prediction = model.predict(x_test)

# Reading actual test dataset
testDF = pd.read_csv(sys.argv[2])
testX = testDF[desiredFeatures]
predictedOutput = model.predict(testX)
for x in predictedOutput:
    print(x)
```

## K nearest neighbour
Given some data from StarCraft players, K nearest neighbours was performed to predict the player's competitive rank
```python
import sys
import pandas as pd
from sklearn.neighbors import KNeighborsClassifier

if len(sys.argv) != 3:
    print("Invalid usage!! Run using 'python3 mypredict.py Gamer.csv UnseenData.csv'")
    sys.exit(-1)

from warnings import simplefilter
simplefilter(action='ignore', category=FutureWarning)

# Read csv
trainDF = pd.read_csv(sys.argv[1])
trainX = trainDF[["Age", "APM", "ActionLatency"]]
trainY = trainDF["LeagueIndex"]

# Create KNN model
knnModel = KNeighborsClassifier(n_neighbors = 5)
knnModel.fit(trainX, trainY)

# Read in predict data
testDF = pd.read_csv(sys.argv[2])
testX = testDF[["Age", "APM", "ActionLatency"]]
yPredict = knnModel.predict(testX)
for x in yPredict:
    print(x)
```