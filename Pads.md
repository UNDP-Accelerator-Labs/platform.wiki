Pads are the primary way information is input, recorded, and presented on the platform. They are used for documenting resources or knowledge in a semi-structured way. In the back-end, the main content of pads is stored in an unstructured ```json``` format.

The Pads module should generally be activated on every instance of the platform. The only instance in which it is not in the SDG Innovation Commons Exchange Suite is the [contributor](https://consent.sdg-innovation-commons.org/) management system. However, viewing and writing rights for the Pads module can be configured differently on each instance in the ```config``` file. In addition, the Pads module interacts with other modules, like the [Templates](https://github.com/UNDP-Accelerator-Labs/platform/wiki/Templates) module and the [Campaigns](https://github.com/UNDP-Accelerator-Labs/platform/wiki/Campaigns) module, which may or may not be activated on a given instance. This means that as a user, you will see different options for creating pads, depending on the configuration of the instance, and on your user rights.

Check the [Config](https://github.com/UNDP-Accelerator-Labs/platform/tree/master/config/edit) README for more information on how the Pads module can be configured.

# Creating pads

[[/images/pads/create.png|Image showing the different steps to create a new pad]]

## Create a blank pad (1)
> Summary navigation: [Left sidebar] <u>New > Pad > Blank pad</u>

<u>What:</u> *Blank* pads are pads that do not follow a pre-defined [template](https://github.com/UNDP-Accelerator-Labs/platform/wiki/Templates). **The only requirement for publication is that you fill out all metadata fields marked with a red star.** Note this is platform dependent, as metadata fields are determined in the ```metafields``` variable in the application's ```config``` file (see for example [ap.js](https://github.com/UNDP-Accelerator-Labs/platform/blob/master/config/edit/ap.js) for the UNDP Accelerator Labs Learning Plans instance).

<u>Why:</u> Blank pads allow you to create singular, personalized document layouts. You can add any type of media and metadata that you want, in the order that you prefer. This is useful when you do not have many documents to contribute, or if each document requires a different formatting.

<u>How:</u> To create a blank pad, either hover over or click on the "New" button in the left sidebar. This will open a drop-down menu, where you will see a "Pad" option. Either hover over or click on the option. This will open another drop-down menu, where you will see a "Blank pad" option. Click on that option.

## Create a pad based on a template (2)
> Summary navigation: [Left sidebar] <u>New > Pad > Use a template > {Template name}</u>

<u>What:</u> *Templated* pads are pads that follow a pre-defined [template](https://github.com/UNDP-Accelerator-Labs/platform/wiki/Templates). This assumes that 1) the template module is activated on the instance you are using; 2) you have at least viewing rights for the template module; 3) if you have writing rights for the template module, you have already created a template, or 4) someone else has created and published a template on the instance. Check the [Templates](https://github.com/UNDP-Accelerator-Labs/platform/wiki/Templates) page for more information on the module.

<u>Why:</u>

<u>How:</u> To create a templated pad, either hover over or click on the "New" button in the left sidebar. This will open a drop-down menu, where you will see a "Pad" option. Either hover over or click on the option. This will open a second drop-down menu, where you will see a "Use a template" option. Either hover over or click on that option. Finally, you will see a third drop down with a list of templates you can use as the basis for your pad. Click on the name of the template you want to use. Note that if there are more than two templates available, you will see a "Filter" input field at the top of the drop-down menu. Use this to quickly find the template you are loking for.

## Contribute to a campaign (3)
> Summary navigation: [Left sidebar] <u>New > Pad > Contribute to a campaign > {Campaign name}</u>

<u>What:</u>
Visit the [Campaigns](https://github.com/UNDP-Accelerator-Labs/platform/wiki/Campaigns) for more information on the module.

<u>Why:</u>

<u>How:</u> To create a templated pad, either hover over or click on the "New" button in the left sidebar. This will open a drop-down menu, where you will see a "Pad" option. Either hover over or click on the option. This will open a second drop-down menu, where you will see a "Contribute to a campaign" option. Either hover over or click on that option. Finally, you will see a third drop down with a list of ongoing campaigns you can contribute pads to. Click on the name of the campaign you want to use. Note that if you are invited to participate in more than two ongoing campaigns, you will see a "Filter" input field at the top of the drop-down menu. Use this to quickly find the campaing you you want to contribute to.

## Import pads (4)
> Summary navigation: [Left sidebar] <u>New > Pad > Import pads</u>

<u>What:</u> The *import module* helps create multiple pads in one batch. It takes an Excel (.xslx) file as input, and creates both a template (using the structure of the .xlsx table) and pads for each entry (row in the .xlsx table).

<u>Why:</u> The import module enables you to integrate data that you collect outside the platform. For example, you may be collecting data through an online form which is stored in tabular format. You may also simply be using Excel or OpenOffice to manage your data on a regular basis.

<u>How:</u> To import pads, either hover over or click on the "New" button in the left sidebar. This will open a drop-down menu, where you will see a "Pad" option. Either hover over or click on the option. This will open another drop-down menu, where you will see an "Import pads" option. Click on that option.


# Editing pads

## Edit a blank pad
### Input media and metadata

### Saving


## Edit a templated pad
### Filling out the template

### Saving

## Edit a pad for a campaign

## Configure pads for import

### Uploading and saving
**There is no intermediary saving mechanism here. You will not be able to save your work on mapping columns to media types and metadata fields in order to come back to it later. You must complete the mapping and upload the data for it to be saved.**

# Viewing pads
## View a single pad

## View connected pads

## View pad reviews
*This depends on whether the Review module is activated. 
Visit the Reviews page for more information.*

# Browsing pads

# Publish pads
## Preprints and reviewed pads

## Internal and external pads
*The viewing rights here depend largely on the governance structure.
See the Governance page for more information.*

# Delete pads
## Single pad

## Multiple pads