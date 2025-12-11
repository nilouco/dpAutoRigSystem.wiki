We can integrate the dpAutoRigSystem into a pipeline using the Pipeliner settings.

Go to the menu _Create/Pipeliner_ to access it.

![dpAR_Doc5_wiki_27_Pipeliner_UI](https://github.com/user-attachments/assets/13f6b7d6-5080-4d8e-b471-521e188282ad)

> Doc5: [Pipeline Info](https://youtu.be/FQWADfOBfcU)

It's a bit technical, but that is how it works:

1. The `dpPipelineInfo.json` file is the most important file for the pipeline system because it stores all the information about folders, preferences, and settings.
2. Usually, its name and path are in `.../maya/scripts/dpAutoRigSystem/Pipeline/dpPipelineSettings.json`.
3. If we want to work with a recommended flexible pipeline, we can leave the `dpPipelineSettings.json` file as the default and create a `dpPipelineInfo.json` file in the `_dpPipeline` folder to load assets and get the pipeline data automatically. Here's a good example:

> [Pipeline Files - Example](https://www.dropbox.com/scl/fi/9qgxxdph0g7hpmm3b3kew/dpAR_Doc5_Files_2025-12-03.zip?rlkey=932k2odtv3sjvxx0rxdnoat0o&dl=1)

* UI:
    - File path: the path and filename to find the `dpPipelineInfo.json`. (R:/Testing/_dpPipeline/dpPipelineInfo.json)
    - drive: the letter of the drive we have our project. (**R:**)
    - studio: the name of the studio. (R:/**Testing**)
    - project: the name of the project. (R:/Testing/**DaniloTest**)
    - wip: folder where we have asset files. (R:/Testing/DaniloTest/**Rigging/WIP**)
    - publish: folder where we export the published rig files. (R:/Testing/DaniloTest/**Rigging/Published**)
    - toClient: folder where we save the published rig zip file to send it to the client. (R:/Testing/DaniloTest/**Data/ToClient**)
    - presets: folder to save publishing presets. (R:/Testing/_dpPipeline/**dpPresets**)
    - addOns: folder to save extra addOn validators. (R:/Testing/_dpPipeline/**dpAddOns**)
    - finishing: folder to save extra finighing validators. (R:/Testing/_dpPipeline/**dpFinishing**)
    - hist: folder where the old wip rig files will be stored after publishing the asset. (R:/Testint/DaniloTest/Rigging/WIP/AssetName/**dpData/dpHist**)
    - old: folder where we put the old published rig files when we publish a new rig version. (R:/Testint/DaniloTest/Rigging/Published/**dpOld**)
    - dropbox: folder to put the published rig zip file into the Dropbox user integration.
    - webhook: the URL address to call a webhook integration.
    - callback: the file to be called after the publishing process is done.
    - Naming:
        + prefix: adds a prefix to the published rig file name if we want, before the asset name.
        + middle: the the naming added to keep a good convention. We use, for example: `_rig_v`.
        + suffix: adds a suffix to the published rig file name if we want, after all.
        + model: part of the name expected to compose the model version used in the asset. We use, for example `_m`.
        + rig: parte of the name expected to compose the rig version. We use, for example `_v`
        + padding: the number of digits we have in the name.
        + capitalize: if we use the first letter as capital and the other not, like `Name`.
        + upper: if we want have all capital letters, like `NAME`.
        + lower: if we want have all minor letters, like `name`.
        + That will do something like this for our naming convention:
            - wip rig file name: `AssetName_m001_v001.ma`
            - published rig file name: `AssetName_rig_v001.ma`

> Doc5: [Pipeline Configuration](https://youtu.be/FBC77MO-_Yw)