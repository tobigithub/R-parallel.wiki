To create a paragraph, simply create a block of text that is not separated by one or more blank lines. Blocks of text separated by one or more blank lines will be parsed as paragraphs.

    library(caret)
    library(rpart)              # CART algorithm for decision trees
    library(partykit)           # Plotting trees
library(gbm)                  # Boosting algorithms
library(doParallel)     # parallel processing
library(pROC)                 # plot the ROC curve
library(corrplot)           # plot correlations

data(segmentationData)      # Load the segmentation data set
dim(segmentationData)
#
trainIndex <- createDataPartition(segmentationData$Case,p=.5,list=FALSE)
trainData <- segmentationData[trainIndex,]
dim(trainData)
#
testData  <- segmentationData[-trainIndex,]
dim(testData)

tree.mod <- rpart(Class ~ .,data=trainData,control=rpart.control(maxdepth=2))
tree.mod

tree.mod.p <- as.party(tree.mod)    # make the tree.mod object into a party object
plot(tree.mod.p)

