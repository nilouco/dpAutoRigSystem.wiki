# Settings
* Language
    - English
    - Français
    - Português
* Validator Preset
    - All checkouts
    - All on
    - First on
* Curve preset
    - Classic
    - Cubic
    - Default
* Curve degree
    - Preset 0
    - Linear 1
    - Cubic 3
* Options
    - Colorize controller: it'll change the controller's shape colors after building the rig
    - Add Option_Ctrl supplementary attributes: create Option_Ctrl extra attributes like ifFkBlend, display, volumeVariation, etc
    - Display joints after creating the rig
    - Display controllers' sub-shapes after rigging
    - Display temporary groups in the Outliner: show or hide the internal script groups for configuration of guides
    - Compose all modules, rigging them together
    - Use Default Render Layer (masterLayer): a setup to avoid hidden controllers in old Maya versions
* Set Prefix: for all created nodes
* Reset: set all the settings to default

# Create
* Template:
    - It'll make the current guides a new blueprint in your template guides folder.
* Translator:
    - It's a tool to help us translate the dpAutoRigSystem to a new language.
    - It starts by asking the collaborator for some information to define the new language package to create, and the author:\
![dpAR_Doc5_wiki_41_Translator_Start](https://github.com/user-attachments/assets/59a30e07-e886-4387-bf57-294c9b66223e)

    - Then, it shows a window to start the translation from English:\
![dpAR_Doc5_wiki_42_Translator_UI](https://github.com/user-attachments/assets/cc1fd59e-438b-497d-81a7-1c7dae565a2d)

        + There's a text field to write the translated text at the bottom.
        + Back: button to return to the previous sentence.
        + Same: button to copy the original English text to the translated text field to use the same text.
        + Next: button to advance to the next sentence.
        + Finish: button to save all the translation sentences in a new language dictionary.
>[!WARNING]
> If we close the Translator UI without finishing all the sentences, we'll lose the work done, sorry!

>[!Note]
> We would like to develop the script to be able to perform custom translations using some online API.
* Pipeliner: 
    - [Pipeliner](https://github.com/nilouco/dpAutoRigSystem/wiki/08-%E2%80%90-Pipeliner)
* Curve Preset
* Validator Preset

# Window
* Dev mode: change the UI to development mode to debug the script
* Reload UI
* Quit

# Help
* About
* Author
* Collaborators
* Donate
* Idioms
* Terms and Conditions
* Update
* Wiki

# Dev
* Verbose (TO DO)
* Check guides
    - Imported guides
    - Guide networks
    - Guide versions
* End progress window

# Current version