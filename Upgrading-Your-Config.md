## Finding your config version
The first thing you have to do is find your config version. If you type `staffcommunication reload` in the console and your config needs to be updated, a warning will be displayed. It will tell you your current config version as well as what the plugin expects it to be. Below, you can find instructions for upgrading from all config versions to the next one. If you are multiple versions behind (for instance, upgrading from version 1 to version 3), you will need to first upgrade to version 2, then from 2 to 3. If you are confused, you can join my discord for support: [discord.gg/e2Hdh97](https://discord.gg/e2Hdh97)

## Instructions
Choose the version you are upgrading from 

<details><summary>Upgrading from version 0 to 1</summary>

### Adding toggle messages
First, you need to add the toggle messages. You can do this by adding the following code WITHIN the messages section of the config file. 
<br>`toggles:`<br>
 &nbsp; &nbsp; `staff:`<br>
 &nbsp; &nbsp; &nbsp; &nbsp; `enable: "yourMessage"`<br>
 &nbsp; &nbsp; &nbsp; &nbsp; `disable: "yourMessage"`<br>
 &nbsp; &nbsp; `admin:`<br>
 &nbsp; &nbsp; &nbsp; &nbsp; `enable: "yourMessage"`<br>
 &nbsp; &nbsp; &nbsp; &nbsp; `disable: "yourMessage"`<br>

</details>