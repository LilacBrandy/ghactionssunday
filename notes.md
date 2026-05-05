For step 1, create a repo using the template option. 
Use the web editor for step 1 code edits and sctions runs.

For step 2, open a codespace to check the application. 

Step 2. Return to the web editor for step 2 - choosing a new action from the marketplace. 
Update the node version to include 22.x - remove 18. Update the action/checkout version to 5.

This action is setting up node on the runner. This will serve our application pre-requisites. Note that it now runs on push or pull request. 

Step 2 cont... Open the Marketplace. https://github.com/marketplace?category=&query=&type=actions&verification=

Review vite.config.js - show that the required data is already there. 
Then add the lines to include the test to the node.js yaml action file. Use the lines from the repo instructions instead of the marketplace. 
Add the build name. 
Add Permissions, be careful to indent the contents and pull-requests line.

Remove the matrix strategy block  and change the node version from a variable to 22.x

Save. 

Go ./src/main.tsx and make a change. In the terminal create a new branch git checkout -b my-feature
Commit and create a pull request - select yes to publish the branch remotely. 

Skip the optional steps for now - we can come back and do those last if we have time. 

Step 3. Packaging
Spend some time in the marketplace reviewing the several docker options. 
Select Docker Login and review the documentation. 
Go back to the instructions and read through the package and publish block. 
For the first run we will use GitHub container registry. 
Make the changes to the yaml file while on a feature branch and create a pull request. 
Once the PR is merged, check the action build. 
Once its complete, go to the Code page and check there is a package listed on the right hand side. 

Step 4. Security
Talk about GH Advanced Security for a minute. 
Go to the repo settings and: 
Choose Advanced Security from the left menu.
Click Enable for Dependency graph if it isn't already.
Scroll down to the Code scanning section and click the Set up drop down within CodeQL Analysis. Select Advanced to create a dedicated workflow file.
Review the workflow file and commit it to the main branch.

Let the code scanning action complete.
Go to the repo Security and Quality tab - check the code scanning section. 

Now we will introduce a vulnerability. 
In the terminal: 
git fetch --all
git checkout -b codeql-test


Step 5. Deployment
Use the Azure Self Service option. 
For the package deployment step - add the following line to the end of the Publish and Package job

    outputs:
      container: ${{ steps.meta.outputs.tags }}


After the deployment has completed and everyone has checked their web app, we can delete the resources. 
To remove the resources in Azure created during this lab, follow the steps below:

Navigate to the Azure portal.
Click on Azure Active Directory and search for the service principal you created, then delete it.
Locate the resource group, likely named something akin to rg-octocollector-staging, by clicking on Resource groups.
Confirm that this is the resource group containing your container app.
If everything looks correct, proceed to delete the resource group.

Also, disable the existing workflow files by changing to:

Runs
on:
  workflow_dispatch: