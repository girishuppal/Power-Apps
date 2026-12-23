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


### Folders and Files
✔️ HelloWorld.tsx (React component file)
✔️ index.ts (entry point)

✔️ ControlManifest.Input.xml (defines input properties for Power Apps)
✔️ HelloWorld.pcfproj (PCF project config file)
✔️ package.json (Scripts & Dependencies)
✔️ pcfconfig.json (CLI build config)
✔️ tsconfig.json (TypeScript config)
✔️ out/ (Compiled build folder)


