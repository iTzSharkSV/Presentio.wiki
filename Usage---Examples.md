`1- Add as a Dependency`

```Bash
# Start off by adding it as project dependency using your preferred package manger. (ig* npm, yarn, pnpm...) 
# You can do so by opening your console & printing the following text:

npm install presentio
# or
yarn add presentio
```

`2- Initializing Presentio`

```Typescript
// Import default fn from package
import Present from "presentio"

// Call fn passing it all necessary params
Present({
  title: 'Title',
  tagline: 'by @author',
  description: 'An awesome description!',
  version: '3-Mil',
  // optional > fg: string, bg: string, clear: boolean
}, $helpMessage);
     // ^ Msg to print upon use of help argument (ig* -h, --help)
```

`2.1- Presentio also includes a built-in fn to ease the process of creating a help message.`

```Typescript
import Present, { helpTxt } from 'presentio';

const cliCmds = {
  commands: {
    prettify: 'add rainbows everywhere'
  },
  flags: {
    rainbow: {
      alais: 'r',
      description: 'girl-in-red?',
      default: false
    }
  }
}

Present({
  ... // same config as above
}, helpTxt(cliCmds));
```