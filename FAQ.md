Here are some frequently asked questions with their answers.

### What is the `editions` property inside `package.json`?

It is the a property used to define the editions that the package provides. This repository serves as the standard for that property. You can learn more about it by visiting the [home page](https://github.com/bevry/editions/wiki).


### Do I need to use the auto loader to use editions?

No. You do not have to use the auto loader to use editions.

Editions can be considered in the following parts:

1. A standardised `editions` property inside your `package.json` file used for defining the editions a package provides

2. This standardised property can then be utilised by optional things due to its standardisation, such as an auto loader that can automatically include the correct edition for the current runtime, or renderers that render the available editions for the consumers awareness. These latter parts are entirely optional, and should not detract or distract from the promotion of the valuable by itself `editions` property.


### Are there other ways of doing this without making use of editions?

Yes, but they are all terrible, hence why editions exists. [Refer to the comparison table on the home page for more information.](https://github.com/bevry/editions/wiki#why-editions)


## How does the editions auto loader work?

It works by cycling through the values of the `editions` property. Editions are already ordered in descending order of preference, so nothing special needs to happen with ordering. Editions auto loader will cycle through each edition until it finds one which syntaxes are not unsupported and successfully loads. If an edition fails to load, it will mark that syntax combination as unsupported, and tries to loads the next one. If no edition is suitable an error is thrown, which would be expected behaviour as it means that no edition works on that environment, so there is nothing else to do besides notify the consumer of that.

The marking of a syntax combination is done as an edition failing to load is unless under exception circumstances is due to at least one of the syntaxes in the combination not being supported. It is impossible to identify exactly which syntax it was, only that the syntaxes of that edition failed, so we blacklist the combination, as to prevent the overhead of such failed attempts for future auto loads.


## How can I debug the auto loading process?

You can set the environment variable `DEBUG_BEVRY_EDITIONS` to `true`, this will output to stderr the relevant failure and stack trace for why editions are failing to load.