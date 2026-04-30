# Using Purple Ops

# Getting Started

After you have successfully logged in, click on **New Assessment** to get started.

![](f4129162ff23a604acd7c6b03ec39e951d59c85d7676694fedf5bbfd000071c3)

Give it a name and a description to suite the engagement. This will create the assessment and after which you can click on the engagement to go into it.

![](be49cc128bcf3f0d8c17f5ff9f5b897bab815f16a5c2c0855144e0c0ecbe3d5f)

To add a new test case, click on **New**. Here you can enter a name, select the Mitre ID you would be testing for and the tactic which most suites your testcase.

![](9f9ac575080112438c19b94cd00c2c9aca40465f36898c86e15542024ff8d990)

When this is created, it would look similar to the below.

![](309da545fed8e530fed20a08ccc69d16e7cb2fb56251c6df632d460b9f517543)

## Updating a Testcase

Clicking on this TTP would bring up the main area for the individual TTP we are exercising as follows:

![](12e14f092c1e11d33dc245c5fa37fc7bc3618c323c59aee59f1a91acf1983793)

Observe the wordings in Red and Blue. As you might have guessed, the Red is for us (The red team) to fill out while the Blue side is meant to be filled out by the client (Ideally someone from the SOC).

If you click on Source(s), Target(s), Tool(s), Control(s) and Tag(s) you will get the option to **Manage**. This is where you add the relevant information. You can select what you add here across all TTPs, so you don't need to repeatedly add the same thing for each testcase.

![](6b9d0a113223deff2d7fb5b61a00c3112e56d2f87dcd75d819d34d567622d236)

When you click on **New** you can enter the name and description.

![](767758b4ba73cf79715adef66b5332371237b94b0931fc8d22062271cc2aaf10)

Once saved, you can select this from the drop down of the relevant option you added it to. You can select multiple if required.

![](53c4705f01ea5402448d8a2464fe6e92a53252e3338f20c3e348f83f7f95bc52)

While self-explanatory, here's a brief description on what Source(s), Target(s), Tool(s), and Control(s) should include:

- Source(s) - Where the attack originates from. e.g: Host or IP address
- Target(s) - What are you running the testcase against? e.g: Host or IP address
- Tool(s) - What tools are you using to conduct the attack? e.g: BloodHound, NetExec
- Control(s) - What are the controls on the client side that detected, logged and alerted? e.g: CrowdStrike, MS Sentinel

Now that we have added what is required, let's take a look at the rest. Given below is what the remaining sections of the Testcase should include:

- Objective - What do you want to achieve by executing this testcase? e.g: Attempt to dump SAM using volume shadow copies.
- Actions - What did you end up doing? what commands were run?
- Notes - You can put anything you want to convey here such as was it blocked? Process terminated when executed? successful? etc.

After entering any details, make sure to click the save button or else everything will be lost if you go back. This is the Green Tick at the top right corner in the portal.

![](56da778693548c218b1b8a86b7927a8cba6db25632f29c6fabab41c849034a19)

## Executing the TTP

Once all the required information is present for the testcase, before you begin executing it, click on the **Start** button. This will get the current data/time stamp of when you ran it. Once you hit start, make sure to save the testcase before navigating away. If not, you might end up manually updating the times if you remember them.

![](94cb36148ea6a37581fbc0f1d791f85ab6d41eafbb2a1b3721d238e0e1d2135d)

Similarly, when done click on **Stop** and save the testcase. You can still manually update these if required.

![](6438d797d3c78f409e75832f9e5978b774f5f3cd84433610715e7b4dd8bfe55b)

## Uploading Evidence

Once the testcase is complete, you need to upload any evidence you got to say you ran it. This could include screenshots of the terminal with the commands executed, files accessed, etc.

In order to upload screenshots, click on the Upload Evidence button below:

![](a8ccd04576d82ccb01ff40cb57e8ed5088661fdedec078418c73cd7132486b21)

***Note: The file will not get uploaded just by selecting it. You need to click on the Save button (Green Tick) in order for it to be uploaded and show up below:***

## Unhiding Testcases

After you have completed the test case and uploaded your evidence, you need to make sure the Blue team from the client side can see this testcase. Because by default all testcases are created Hidden until you mark them visible to the Blue side. You mark it visible once its completed. Initially you will notice the icon as follows:

![](b497c25a198c10dbe3a63a65cec3aae7e79d7f09d636d0aa251304cf1ea167bb)

There are two ways to mark it visible. First as you can see from the screenshot above is the **eye** icon under the **Actions** tab:

![](02516a52a4036d784fd568ff17247c32b4ef1c3062c26e753904157d21ae3869)

The other is within the testcase itself:

![](b7ab7d4675302d9f3e55a0bb6196762d8e41b311530044903fec5f9f66ac698c)

## Duplicating Testcases

Sometimes you may need to run a testcase more than once. Might be for different circumstances but the process to duplicate it is pretty simple.

Next to the testcase under the Actions tab, select the yellow button to duplicate it:

![](e4c46f4b8264dc3a1ebab6bfa019a3d1ef1af51bac74bfd2bfe20f582cbd2082)

This will create a copy as follows:

![](cd806c75c5850accc73761beaa03e8b398c7f877d537f5c741f409330b97713b)

While the main data would remain, you will need to select the source, target and tools to match the new instance. And of course you can modify it to suite your new circumstance.

## Deleting a Testcase

For whatever reason if you want to delete a testcase, you can simply click on the red bin icon under the actions tab to delete it:

![](166011326835fdbccd1d95a13470fc1aeea0b8c194632c2fa7eb2a8ae8bb01ff)