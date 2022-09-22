### [[Previous Step|Step 6]]

# Demo

Now that we have the solution packaged, we will deploy it to our tenant.

## App Catalog

This section will add the SPFx package to an app catalog and deploy it.

1. Access the site collection containing the target app catalog
2. Click on `Apps for SharePoint` from the navigation
3. Click on the `Upload` button to add your SPFx package
![App Catalog](images/app-catalog.png)
4. Select your SPFx package and click on `OK` to add it to the app catalog
![Upload App](images/upload-spfx-package.png)
5. Click on `Deploy` to make the solution available to other site collections
![Deploy App](images/deploy-solution.png)

## Add App to Site

This section will go over adding the app to the site.

1. Access the site that has the target list to apply the custom list form to
2. Click on `Site Contents` from the navigation
3. Click on `New`->`App`
![Add App](images/add-app.png)
4. Click on `From my organization` and then select the custom forms solution
![Install App](images/install-app.png)

## Create List Form Manager Page

The app has two solutions, the custom list forms and the helper webpart. This section will go over creating the page to apply/remove the custom list forms.

1. From the navigation, select the `Pages` library and click on `New`->`Site Page`
![Add Page](images/add-page.png)
2. Add a title, and click on the `+` icon to add a webpart to the page
![Add WebPart](images/add-webpart.png)
3. Select the `ListFormManager` webpart from the `Advanced` section
![Select WebPart](images/select-webpart.png)
4. Click on the `Edit` button to select the target list
![Edit WebPart](images/select-webpart.png)
5. Select the target list from the drop down and click on the `Save` button
![Select List](images/select-list.png)
6. Click on the `Configure List` button and click on the `Apply Custom Forms` button to apply the custom list forms
![Configure List](images/configure-list.png)

## View Custom List Forms

1. Access the list we applied the custom list forms to
![View List](images/view-list.png)
2. Click on `+ New` to view the new form
![New Form](images/new-form.png)
3. Click on the item to display the view form
![View Form](images/view-form.png)

## Remove Custom List Form

This section will remove the custom list forms.

1. Access the `List Form Manager` page we created earlier
2. Edit the page
3. Click the `Configure List` button
4. Click the `Clear Custom Forms` button to remove the custom forms
5. Access the list we updated
6. Validate the forms have reverted
