## Release
- Review [CHANGELOG.md](https://github.com/techservicesillinois/SecOps-Tools/blob/main/CHANGELOG.md)
  - Add notes below as appropriate to release
- Receive tagged version from the development team
- Visit the releases page of your repository in GitHub
- Draft a new release  
![image](https://user-images.githubusercontent.com/25675046/124157718-b269ef00-da5e-11eb-81b2-7ab6b7b198f7.png)
- Select the tag version from the drop down list, the title of which should be the same as the version number, and a description derived from the `CHANGELOG.md`
  - Click "Publish release"  
  ![image](https://github.com/techservicesillinois/splunk-soar-template/assets/4566388/c10f9c66-2d16-4b91-a122-9b85e77f793b)
- After the Publish button is pressed, the automation will automatically install the release to the production server
- On the releases page, you should see something similar to below:  
![image](https://user-images.githubusercontent.com/25675046/124157841-d6c5cb80-da5e-11eb-9acd-c0b3ef45e1df.png)
- On the GitHub Actions Page, you should see the release version among the most recent builds:
![image](https://user-images.githubusercontent.com/25675046/124158308-5d7aa880-da5f-11eb-82d7-d50e230feeff.png)
- Log into SOAR, select Apps, search for your app and verify that the version in the drop down reflects the tag you just released.
![image](https://github.com/techservicesillinois/splunk-soar-template/assets/4566388/166297c0-675b-4651-aefa-dc75cd046298)

## Rollback
### Note: Deleting a release will not remove any code or tags
- Visit [SecOps-Tools Releases Page](https://github.com/techservicesillinois/SecOps-Tools/releases)
- Select the latest release  
![image](https://user-images.githubusercontent.com/25675046/124159320-a3843c00-da60-11eb-8eeb-05ff38474fe3.png)
- Delete the latest release  
![image](https://user-images.githubusercontent.com/25675046/124159364-b26aee80-da60-11eb-8543-730b7dc9550d.png)
- Confirm deletion  
![image](https://user-images.githubusercontent.com/25675046/124159470-d1698080-da60-11eb-9f6d-ba4d4f2231ed.png)
- Edit previous release, **which is now the latest release**, to kick off redeployment
  ![image](https://user-images.githubusercontent.com/25675046/124160277-b9463100-da61-11eb-8a8b-ed43161bc29f.png)
  - Add a note that this is a rollback in the description; include a reason and the date  
  ![image](https://user-images.githubusercontent.com/25675046/124160652-1641e700-da62-11eb-8d73-bf560257deeb.png)
  - Click "Update release"
- Once clicked, rollback will deploy
- On the [GitHub Actions Page](https://github.com/techservicesillinois/SecOps-Tools/actions), you should see the release version among the most recent builds:
![image](https://user-images.githubusercontent.com/25675046/124158308-5d7aa880-da5f-11eb-82d7-d50e230feeff.png)
- Optionally, login via SSH and verify the un-installation completed.
```sh
$ ssh <netid>@csoctools01.techservices.illinois.edu
$ # Complete your 2-factor login 
$ pip3 list | grep SecOpsTools
SecOpsTools            0.4.0
```