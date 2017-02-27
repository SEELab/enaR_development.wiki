**enaModels: Ecosystem Network Models**

*Adding a new model*

0. In the *enaR* repo, pull a new feature branch (``` git checkout -b
   <NAME> ```) off of *develop* and name it for the model being added
   (10 characters or less).
1. Start **R** and set the working directory to *enaR/data*.
2. Pack your model into a *network* object and create a vector of the
   model's information (i.e. "Model", "File.Name", "n", "reference",
   "Units", "Latitude","Longitude","type") with **NA** used for any
   unknown information. It can be handy to create a small **R** script
   to do this, I suggest doing this in
   [**enaR_development/src**](https://github.com/SEELab/enaR_development)
3. Use ```load("enaModels.rda")``` and ```load("enaModelInfo.rda")```
to bring the models and their associated information into memory
4. Use ```enaModels <- list(enaModels,<NEW MODEL>)``` and ```enaModelInfo
   <- rbind(enaModelInfo,<NEW MODEL INFO>)``` to add the new model and
   it's information
5. Add the name of the model to the ```enaModels``` with
   ```names(enaModels)[length(enaModels)] <- enaModelInfo[nrow(enaModelInfo),"Model"]```
6. Overwrite the old files in *enaR* with
   ```save(enaModels,"enaModels.rda")``` and
   ```save(enaModelInfo,"enaModelInfo.rda")```
7. Add, commit and push your changes to github and then request that
   these changes get merged into *develop*
