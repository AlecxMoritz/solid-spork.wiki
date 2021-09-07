# Welcome to solid-spork

This project intends to be a tool for React developers to use to spend less time setting up new component files, and more time actually building them.

### MVP
Tool is capable of taking in a component name, and scaffolding out a folder containing a component, test, story, and index file under a `components/` folder

#### Stretch goals 
* the tool can accept a flag to make the new component as 'common' and create the new folder and files under an existing `'component/common'` directory.
* tool can add an `export * from 'components/[ComponentNamme]` to a `components/index.js` or `components/common/index.js`
* tool is capable to figuring out which extension is most used & uses that extension
* tool can run a 'set up' workflow 'always create as common', 'never create as common', 'common dir', 'component dir' setting and etc.

# Dependencies

### Major
Node