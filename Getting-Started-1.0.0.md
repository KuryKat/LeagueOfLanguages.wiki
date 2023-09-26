# Getting Started with League Of Languages - v1.0.0

Welcome to the "Getting Started" guide for "League Of Languages". This guide will walk you through the process of setting up and using the script to customize the language settings of your League of Legends client. Whether you're a new user or an experienced player looking to change your in-game language, this guide has you covered.

## Prerequisites

Before you begin, ensure that you have the following prerequisites in place:

1. **PowerShell:** "League Of Languages" is a PowerShell script, so make sure you have PowerShell installed on your **Windows**<sup><a id="A1" href="#F1">1</a></sup> computer. You can download it from the official [PowerShell website](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell).

## Installation

Follow these steps to get "League Of Languages" up and running:

1. **Download the Script:**
   - Clone or [Download](https://github.com/KuryKat/LeagueOfLanguages/releases/latest) the "LeagueOfLanguages.ps1" script from the [GitHub repository](https://github.com/KuryKat/LeagueOfLanguages) to your computer.

2. **Open in Text Editor:**
   - Open the "League Of Languages.ps1" file in your preferred text editor. You can use the default Notepad or any code editor of your choice.

3. **Configure Language:**
   - In the script, locate the `$LOCALE` variable. This variable defines your preferred language. You can find a list of supported language codes in the [Locale List](https://rentry.co/league_locales).
   - Update the `$LOCALE` variable to your desired language code (e.g., `"en_US"` for English USA or `"en_GB"` for English Great Britain).

    ![Screenshot Switching Language Variable](https://github.com/KuryKat/LeagueOfLanguages/assets/57152799/f766463d-dcfb-402b-80af-3b279824f531)

   - (OPTIONAL) Configure any of the other variables, if needed. For example change the `$DESKTOP_PATH` if your Desktop is not on the `C:/` Disk or the `$LEAGUE_CLIENT_LOCATION` if your League Of Legends is not installed on the Default Installation Folder.

    ![Screenshot Switching Other Variables](https://github.com/KuryKat/LeagueOfLanguages/assets/57152799/3e45208c-0a31-43dc-9959-35aa614d7fe6)

4. **Save the Script:**
   - Save the script with your changes.

## Running the Script

Once you've configured the script, it's time to run it:

1. **Execute the Script:**
   - Right-click on the "League Of Languages.ps1" file.
   - From the context menu, select "Run with PowerShell".

    ![Screenshot Executing the Script](https://github.com/KuryKat/LeagueOfLanguages/assets/57152799/a360d4de-2a63-4d2e-8903-ac88b8d0a33f)

2. **Confirmation and Shortcut:**
   - If everything goes well, you should see a confirmation message indicating that the Shortcut was created successfully.
   - A new League of Legends shortcut icon will appear on your desktop.

    ![Screenshot of Confirmation Output](https://github.com/KuryKat/LeagueOfLanguages/assets/57152799/1afd43b3-fe77-4b27-9b05-f4faf908c36a)

## Playing the Game

Now that you've successfully configured and run the script, you're ready to play League of Legends in your chosen language:

1. **Launch the Game:**
   - Double-click the **new** League of Legends shortcut icon on your desktop to launch the game.

2. **Log In:**
   - Log in to your League of Legends account. On this step the Riot Client will already have the chosen Language! That's a sign that it worked!

    ![Screenshot of Riot Client](https://github.com/KuryKat/LeagueOfLanguages/assets/57152799/eaa3b425-db9c-4db4-b602-3bc256345ced)

3. **Enjoy the Game:**
   - You can now enjoy playing League of Legends in your selected language!

    ![Screenshot of League Client](https://github.com/KuryKat/LeagueOfLanguages/assets/57152799/1c64d2ee-a03a-4fd7-a539-6e96d6b4bd98)

## Troubleshooting

If you encounter any issues during the installation or language change process, refer to the [[Troubleshooting|Troubleshooting-1.0.0]] section of this wiki for common solutions and tips.

Congratulations! You've successfully set up "League Of Languages" and are now ready to experience League of Legends in your preferred language.

If you have any questions or need further assistance, don't hesitate to reach out or consult the [[FAQ|FAQ-1.0.0]] section of this wiki.

Happy gaming!

<sup>1. At present, the script only supports Windows machines. However, we welcome contributions from individuals interested in extending its compatibility to other operating systems! <a id="F1" href="#A1">↩</a></sup>
