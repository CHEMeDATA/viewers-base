# viewers-base

This repository contains the javaScript base class of all [CHEMeDATA](https://github.com/orgs/CHEMeDATA) derived ["viewer"](https://github.com/orgs/CHEMeDATA/repositories?q=viewer). Viewers are classes used to display informations about object classes (NMR spectra, etc.) their names end with `-viewer`. 

# Role

This javaScript base class features:
- Offer methods enabling derived-class developers to concentrate on their main objectives.
- Homogeity of methods and data structure for easy (re)use.

# Setup and Usage

In principle this is automatically loaded with the derived classes you use. If not, get this file into your ./src folder with:

```zsh 
mkdir -p "src"
wget -O src/viewerBase.js https://raw.githubusercontent.com/chemedata/viewers-base/main/src/viewerBase.js
```

Place this import statement at the very beginning of your JavaScript file, right above your derived class definition.

```js 
include... 

import { ViewerBase } from 'viewerBase.js';

export class MyViewer extends ViewerBase {
  constructor(viewerDataPassed, svg, settings) {

    console.log("Custom rendering logic here");
  }
}
```

