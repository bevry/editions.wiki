Here are some frequently asked questions with their answers.

### What is the `editions` property inside `package.json`?

It is the a property used to define the editions that the package provides. This repository serves as the standard for that property. You can learn more about it by visiting the [home page](https://github.com/bevry/editions/wiki).


### Do I need to use the auto loader to use editions?

No. You do not have to use the auto loader to use editions.

Editions can be considered in the following parts:

1. A standardised `editions` property inside your `package.json` file used for defining the editions a package provides

2. This standardised property can then be utilised by optional things due to its standardisation, such as an auto loader that can automatically include the correct edition for the current runtime, or renderers that render the available editions for the consumers awareness. These latter parts are entirely optional, and should detract or distract from the promotion of the valuable by itself `editions` property.


### Are there other ways of doing this without making use of editions?

Yes, but they are all terrible, hence why editions exists. [Refer to the comparison table on the home page for more information.](https://github.com/bevry/editions/wiki#why-editions)

