# Purple Team: Setting up Twilight

# Table of Contents

- [Twilight](#PurpleTeam:SettingupTwilight-Twilight)
- [Setup](#PurpleTeam:SettingupTwilight-Setup)
- [Reference](#PurpleTeam:SettingupTwilight-Reference)

# Twilight

Access Note

Access is highly restricted is provided on a need by need basis.

Contact [Matt Stiles](/display/~mstiles@cybercx.com) or [Willem Mouton](/display/~wmouton@cybercx.com) for access.

Twilight is an internally developed tool that ingests the assessment JSON from [Setting up Purple OPS](/display/STA/Setting+up+Purple+OPS) and produces a CyberCX Purple Team report `.docx`.

# Setup

The repository from [Bitbucket](/display/STA/Bitbucket)

```
sudo eval `ssh-agent -s`
sudo ssh-agent PATH/TO/BITBUCKET/SSH/KEY
sudo git clone ssh://git@bitbucket.cybercx.com.au:7999/ptpriv/twilight.git -c /opt/
```

Install the required dependencies

```
cd /opt/twilight
sudo python3 -m venv .
source ./bin/activate
sudo ./bin/pip3 install -r requirements.txt
```

Within [Setting up Purple OPS](/display/STA/Setting+up+Purple+OPS) click into the exercise, then click the **`Export...`** drop down button, then select **`Entire Assessment`**.

Do not download the ZIP to a managed device (because AV/EDR will not like the contents).

Generate CyberCX Purple Team report using Twilight. The output is called `output.docx` .

Remember

Use the **`twilight-gen-purpleops-public.py`** version.

```
./bin/python3 PATH/TO/BITBUCKET/twilight-gen-purpleops-public.py -i PATH/TO/ENTIRE/ASSESSMENT/ZIP -cs [CLIENTSHORTNAME] -cl [CLIENTLONGNAME]
```

# Reference

- <https://bitbucket.cybercx.com.au/projects/PTPRIV/repos/twilight/browse>