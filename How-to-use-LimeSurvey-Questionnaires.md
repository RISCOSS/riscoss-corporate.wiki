Contextual indicators used in the risk analysis are gathered using questionnaires to be filled by the user. These questionnaires are implemented using the LimeSurvey tool ([www.limesurvey.org](www.limesurvey.org)), one questionnaire can be associated to the platform layers. The platform collect all the contextual indicators defined in the layer they belong to.

The data from LimeSurvey is imported using a data collector (see [Lime Survey Data Collector](https://github.com/RISCOSS/riscoss-data-collector/wiki/LimeSurvey-RDC)), like the other indicators. But, the LimeSurvey data collector is special, it is not configured in the same way that the other data collectors are. The main difference is that the collector is not run automatically, it is run when a user submits a survey.

# Step 1. Configuring the connection to the LimeSurvey account
The **username** and **password** for LimeSurvey are set on a per-domain basis, configure the LimeSurvey server, username and password, select Administor Wiki in the upper left hand corner, then in the administration panel, select RISCOSS at the bottom of the left panel. This configuration page allows configuring both the location of the Risk Data Repository (which may be embedded or external) and the LimeSurvey server (which is always external).

# Step 2. Configuring the Questionnaire
The user can configure a questionnaire for each Layer. Filling the field “**Data collection survey URL (if applicable)**" with the survey public URL. This field can be filling editing the corresponding Layer, following the next instructions:
## Step 2.1. Go to the **Layer index**, in the **Layer Menu**
![Layer manager menu](images/UI/LayerManager_menu.png)

## Step 2.2. Choose the Layer you want to configure from the list
![Layer Index](images/UI/LayerIndex.png)

##Step 2.3. Edit the Layer using the button **EDIT**
![Layer form](images/UI/Layer_form.png)

##Step 2.4. Fill the field **Data collection survey URL**
![Layer edit form](images/UI/LayerEdit_form.png)
