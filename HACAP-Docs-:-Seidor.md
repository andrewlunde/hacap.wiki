Welcome to the hacap wiki!

![image](https://user-images.githubusercontent.com/5446486/183523921-ef7ed211-a7fc-48fd-a072-25c2a6022b33.png)


![image2](https://user-images.githubusercontent.com/5446486/183524239-5fd75d22-46dc-44ed-819a-2efd925aac68.png)

![image3](https://user-images.githubusercontent.com/5446486/183524313-8ffc72dd-beb2-4e1f-afd8-2b08c634140a.png)


![image4](https://user-images.githubusercontent.com/5446486/183524838-935163f0-59fa-4aad-8f04-f561ad9cbda0.png)

![image5](https://user-images.githubusercontent.com/5446486/183524853-e5f8ea3d-c530-4854-a793-6b7f3d81f48e.png)

![image6](https://user-images.githubusercontent.com/5446486/183524869-5d176db2-606d-4950-b607-51b143c1873d.png)

![image7](https://user-images.githubusercontent.com/5446486/183524888-1365b83c-26d0-48e5-9ea0-ba96ce79d220.png)

![image8](https://user-images.githubusercontent.com/5446486/183524905-2cdf3ceb-60b2-437d-897d-4306e100f613.png)

![image9](https://user-images.githubusercontent.com/5446486/183524924-5a1a1849-256e-49b2-95b0-80b71320362c.png)

![image10](https://user-images.githubusercontent.com/5446486/183525114-daa065e7-64cf-4e25-b4e3-f6944987567c.png)

![image11](https://user-images.githubusercontent.com/5446486/183525130-0f61b086-439f-4968-9162-420553a63319.png)

![image12](https://user-images.githubusercontent.com/5446486/183525143-5ae82bcd-e45e-4591-afe9-19ce5d0ecefa.png)

Open the top level package.json file and change line 8 to version 14.x
"node": "14.x"

This will be fixed in an upcoming release of the generator.

Check [NOTES.md](http://notes.md/) for info on how to specify which HANA DB to use if more than one are available.

There is an issue with the hdi-deploy archive.  If you watch the logs,you'll see this.

cf logs hacap-db-deployer

errno ENOTFOUND
network request to http://nginx-redirector.repo-cache.svc.cluster.local/repository/appstudio-npm-group/@sap/hdi-deploy/-/hdi-deploy-4.4.1.tgz failed, reason: getaddrinfo ENOTFOUND nginx-redirector.repo-cache.svc.cluster.local

Create this file: hacap/db/package.jsonx
--- BEGIN
{
  "name": "deploy",
  "dependencies": {
    "@sap/hdi-deploy": "^4"
  },
  "engines": {
    "node": "14.x"
  },
  "scripts": {
    "start": "node node_modules/@sap/hdi-deploy/deploy.js"
  }
}
--- END

There is a post-build command that copies it into the proper place AFTER the cdx build phase.
- cp -f db/package.jsonx gen/db/package.json

Note the sample application created by the hana academy generator provides tow html5 applications.

![image13](https://user-images.githubusercontent.com/5446486/183525244-e6a2fdee-5157-4712-a84a-6e8f84e68a64.png)

Note:  After every deploy you must reassign the hacap role collections to your user.

![image14](https://user-images.githubusercontent.com/5446486/183525296-2ad27a89-9559-4d87-955c-d680dd30ac50.png)


Also of Note:  Run this command to find the link to the latest NodeJS versions in CF.

ver=$(cf buildpacks | grep nodejs | cut -d '-' -f 4 | cut -d '.' -f 1-3) ; echo ; echo "Browse to this page for nodejs versions available in this buildpack." ; echo ; echo "[https://github.com/cloudfoundry/nodejs-buildpack/releases/tag/$ver](https://github.com/cloudfoundry/python-buildpack/releases/tag/$ver)" ; echo

Browse to this page for nodejs versions available in this buildpack.

https://github.com/cloudfoundry/nodejs-buildpack/releases/tag/v1.7.72

The HTML5 (Fiori and Non-Fiori) app links are located at the subaccount(not space) level.

At this point the project was building and deploying and running properly.  Good time to tag the git commit for future reference.

git tag pre_fiori -a -m "Project working before additional Fiori Apps added."
git push origin --tags

Now we're going to run the Fiori generator for the application.

![image15](https://user-images.githubusercontent.com/5446486/183525375-20f1e005-0a7a-4bf4-b2db-b93c05ee92f8.png)

![image16](https://user-images.githubusercontent.com/5446486/183525398-e5e74d93-84e0-4911-b139-f12774cdbced.png)

![image17](https://user-images.githubusercontent.com/5446486/183525442-0f27c57f-203f-4cca-87ce-131c1f0ffa7e.png)

We'll just build another app against the Sales entity.

![image18](https://user-images.githubusercontent.com/5446486/183525550-efce5af6-f383-47d4-a30b-e659e10f5fb6.png)

![image19](https://user-images.githubusercontent.com/5446486/183525558-48479e6a-87a9-407b-bf1d-9c3803c52c92.png)

![image20](https://user-images.githubusercontent.com/5446486/183525568-cc3efee4-65bd-451a-beaf-92bd5920bd18.png)

![image21](https://user-images.githubusercontent.com/5446486/183525759-7d7b019f-cc78-4da7-b8c5-76109d3a8db3.png)

![image22](https://user-images.githubusercontent.com/5446486/183525772-e17f0d66-9d43-4a85-931e-46447cb2846f.png)

![image23](https://user-images.githubusercontent.com/5446486/183525787-002498f7-fcf4-4a68-9ef5-ccec33089545.png)

![image24](https://user-images.githubusercontent.com/5446486/183525849-ad516bf0-b503-480c-a1ba-3d941833dc8d.png)

![image25](https://user-images.githubusercontent.com/5446486/183525860-317a7136-f692-4ef7-ae88-d920cae34259.png)

Notice that now there is a hacapsales folder under the app folder.

![image26](https://user-images.githubusercontent.com/5446486/183525957-5121d68a-5f79-4c03-b73f-47e360223525.png)

Also (unfortunately) notice that the mta.yaml file has been rewritten to include the lines necessary to build and deploy the new html5 app.

Rebuild / Redeploy

mbt build ; cf deploy mta_archives/hacap_0.0.1.mtar

Test that things are working properly and if desired, drop another tagged commit.

git tag post_fiori -a -m "Project working after a Fiori App added."
git push origin --tags




