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
- Log into SOAR, select Apps, search for your app and select the previous version from the dropdown list
![image](https://github.com/techservicesillinois/splunk-soar-template/assets/4566388/95d22b26-be1f-4d5a-ae4d-4a43d72c0213)

