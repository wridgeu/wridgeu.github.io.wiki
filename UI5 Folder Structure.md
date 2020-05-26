Fore more detailed information [visit the official documentation](https://sapui5.hana.ondemand.com/#/topic/003f755d46d34dd1bbce9ffe08c8d46a). Additionally check out the basic files of a UI5 application [here](https://sapui5.hana.ondemand.com/#/topic/28b59ca857044a7890a22aec8cf1fee9.html).

I myself use the [UI5 Tooling](https://github.com/SAP/ui5-tooling) or the [Easy UI5 Generator](https://github.com/SAP/generator-easy-ui5) for project scaffolding and overall work (serve on localhost, build etc.).

# Basic UI5 Project Folder Structure

```
.
├── root
│   ├── webapp
│   │   ├── controller
│   │   ├── i18n
│   │   ├── localService
│   │   ├── model
│   │   ├── test
│   │   └── view
│   ├── Component.js
│   ├── index.html
│   ├── manifest.json
│   └── test.html
├── .project.json
├── neo-app-json
└── pom.xml
```

# Basic UI5 MTA Project Folder Structure (WebIDE)

```
.
├── mta_projectName
│   ├── UI5AppProjectName
│   ├── (Launchpad)
│   ├── mta_projectName_appRouter
│   └── mta_projectName_ui_deployer
├── mta.yaml
└── xs-security.json
```