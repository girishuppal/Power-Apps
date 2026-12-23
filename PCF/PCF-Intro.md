# Power Apps Component Framework (PCF)
---

### How to Setup?

> [!Note]
> Pre-requisites
> - [x] Node.js
> - [x] Visual Studio Code
> - [x] Power Platform CLI (pac)


Create scaffolding
pac pcf init --namespace GirishNamespace --name HelloWorld --template field -fw react --run-npm-install


npm run build
npm start watch
Opens a browser test harness

Push to Dataverse
pac pcf push --solution-prefix dev

### Hello World PCF Control



npm run build
npm start watch

npm start

If Error
npm install --save-dev ajv



### Folders and Files
✔️ HelloWorld.tsx (React component file)
✔️ index.ts (entry point)

✔️ ControlManifest.Input.xml (defines input properties for Power Apps)
✔️ HelloWorld.pcfproj (PCF project config file)
✔️ package.json (Scripts & Dependencies)
✔️ pcfconfig.json (CLI build config)
✔️ tsconfig.json (TypeScript config)
✔️ out/ (Compiled build folder)



PCF Control Types
1. Standard
1. React (Virtual)


Property Types
1. Input 
1. Output
1. Bind


1. Field Control
2. Dataset Control

pac pcf init -n <controlname> -ns namespace -t field

## Deploy control to Dataverse


Creates a Solution folder
pac solution init --publisher-name 'Girish Uppal' --publisher-prefix giri

pac solution add-reference --path <path-to-control-folder>

From Visual Studio
msbuild /t:build /restore (creates unmanaged solution)
or 
msbuild /p:configuration=release (creates managed solution)


pac pcf push --publisher-prefix giri
