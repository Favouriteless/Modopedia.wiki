<p align="center">
  <img src="https://i.imgur.com/Tuhw57k.png" alt="Modopedia Banner"/>
</p>
<p align="center">
    <a href="https://discord.gg/UkVgJ9nb5y">
        <img src="https://img.shields.io/discord/925204287540322314?logo=Discord&logoColor=white&label=Discord&color=peru" alt="Discord Shields.io"/>
    </a>
    <a href="https://ko-fi.com/favouriteless">
        <img src="https://img.shields.io/badge/Ko--Fi-Donate-peru?style=flat&logo=kofi&logoColor=white" alt="Ko-Fi Shields.io">
    </a>
</p>

Modopedia is a data-driven guidebook and in-game documentation mod for Minecraft available on Neoforge and Fabric. It 
features an extensive API and a wide range of out-of-the-box content.

**Disclaimer:** Most of the content on this wiki is tailored towards the most recent version of Modopedia. I've done my best to include notes for when specific features were added, but it is possible I have missed some.

## Getting Started

### Installation

If you're a user or modpack developer, please refer to Modopedia's [CurseForge](https://www.curseforge.com/minecraft/mc-mods/modopedia) or [Modrinth](https://modrinth.com/mod/modopedia) pages.

For mod developers, go to [[Environment Setup]]

### Prerequisites

This documentation expects you to have passing knowledge of a few prerequisites before attempting to use the mod:

* A decent text editor, for example Visual Studio Code. I highly advise against using something like Notepad as it won't have support for JSON syntax highlighting.
* Knowledge of the basic structure of Minecraft's [Datapacks](https://minecraft.wiki/w/Data_pack) and [Resource Packs](https://minecraft.wiki/w/Resource_pack).
* Knowledge of basic JSON syntax.

<details>
<summary>For mod developers</summary>

* You'll need to be able to navigate the API yourself, this documentation outlines the basic installation process and features available, but all the details will be in the JavaDocs on the API classes.

</details>

### Data Types

Some components will use non-JSON data types with their own restrictions and rules such as FString or HString. These types are as follows:

Type    | Description
------- | --------------------------
FString | Formattable String, this is a string which supports Modopedia's [[Text Formatting]] tags.
HString | Hex String, a 6 digit hexadecimal number represented as a string, without a hash. e.g, "FF0000" is bright red.
*[]     | Any data type followed by [] is an array of that type.

If the default value of a field is marked as an asterisk *, check the description as it isn't as simple as just a value.

### Create your first Book

After installing the mod, head over to [Creating a Book](https://github.com/Favouriteless/Modopedia/wiki/Creating-a-Book) to start working on your first book.