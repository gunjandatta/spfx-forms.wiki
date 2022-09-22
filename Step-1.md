# Create the SPFx project

We will be using [Node Package Manage](https://www.npmjs.com/) to manage our libraries.

### Create the Project Folder

Create the project folder, by running the following command:

```
mkdir spfx-forms
cd spfx-forms
```

### Create the SPFx Forms Extension

```
yo @microsoft/sharepoint
```

Enter the following options: _(Use default option if not displayed below)_

* Solution Name: **spfx-forms**
* Type of Solution: **Extensions**
* Type of Extension: **Form Customizer**
* Form Customizer Name: **CustomForm**
* Framework: **No Framework**

## Update Build Process

### package.json

Update the SPFx package.json build process to include a package option.

```json
{
    "scripts": {
        "build": "gulp bundle",
        "clean": "gulp clean",
        "package": "gulp clean && gulp build --ship && gulp bundle --ship && gulp package-solution --ship",
        "test": "gulp test"
    },
}
```

## Add SharePoint Framework w/ Bootstrap

Run the following command to add the [gd-sprest-bs](https://github.com/gunjandatta/sprest-bs) library.

```
npm i --save gd-sprest-bs
```


### package.json

Update the SPFx package.json build process to include a package option.

```json
{
    "scripts": {
        "build": "gulp bundle",
        "clean": "gulp clean",
        "package": "gulp clean && gulp build --ship && gulp bundle --ship && gulp package-solution --ship",
        "test": "gulp test"
    },
}
```

### [[Next Step|Step 2]]