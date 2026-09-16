
At first - thanks for supporting this project, much appreciated! To keep things clean and avoid chaos, please follow this simple branch workflow
if you want to help developing the integration further.

## Branch structure

<br/>

```mermaid

    %%{init: {"themeCSS": ".edgeLabel, .edgeLabel p { font-size: 12px !important; line-height: 1.2 !important; background-color: transparent !important; } .labelBkg { background-color: transparent !important; } .edgeLabel rect { fill: transparent !important; opacity: 0 !important; }"}}%%

    flowchart TB

    main[":main branch
    Holds current release
    Locked - *NO* PR's!"]

    develop[":develop branch
    central mergepoint,
    development + beta code
    Fork from here!"]

    main ~~~ develop
    develop -.->|New release only:<br/>FF merge.| main


    develop_tom[":develop_tom
    working branch

    my changes go here"]

    develop_you[":develop_you
    your working branch
    (created from :develop)
    → your changes go here ←"]

    develop_someone[":develop_someone
    working branch

    their changes go here"]

    develop_sometwo[":develop_sometwo
    working branch

    their changes go here"]

    develop <-.->|My FF merges| develop_tom
    develop <-.->|Your PR's| develop_you
    develop <-.->|Their PR's| develop_someone
    develop <-.->|Their PR's| develop_sometwo



    style main stroke:red,color:red
    style develop stroke:green,color:green
    style develop_you stroke:green,color:green
```

## Contributions: Getting ready, step-by-step

- **Fork this repository first**<br/>
  Please fork the repository and do your work in your own copy.

- **Create your own working branch**<br/>
  Create your branch based on `develop` (select develop branch, then create your
  own working branch from it).

      git checkout develop
      git pull
      git checkout -b develop_yourname

- **Start coding 🙂**  (you can find a lot of development-related information [here](./Development-and-Testing)) <br/>

## Some simple guidelines

- **Keep your branch up to date**<br/>
  Before opening or updating a PR, please sync your branch with the latest
  `develop`.

- **Keep your branch focused**<br/>
  One topic per pull request is much easier to review than one huge mixed change.

- **Keep responsibilities in the correct repository**<br/>
  - Changes to Home Assistant's config flow, devices, entities, translations,
    coordinator behavior, or presentation belong in this repository,
  - Changes to controller addresses, scaling, ranges, enum options, hydronic
    roles, sensor resolution, validation, or write rules have to go into
    [`trovis-modbus`](https://github.com/Tom-Bom-badil/trovis-modbus) instead.

- **Before opening a pull request: Run some basic checks**<br/>
  Please run the following scripts to perform the basic formatting and repository checks.

      script/format.sh
      script/hasscheck.sh

- **Always create your pull request against `develop`**<br/>
  All new features, fixes and experiments must go into `develop` first. The
  `main` branch is configured to auto-reject direct PR's, as it's main task is
  to hold the code of the current release.

- **A short description helps a lot**<br/>
  Please briefly describe what you changed, why you changed it, and whether you
  already tested it.

- **Keep your pull requests editable**<br/>
  When opening the PR, keep **Allow edits by maintainers** enabled. This makes it
  much easier to help with small fixes, cleanup, merge conflicts, or targeting
  the right branch.


<div align="center" font-size="large">**❤️ Once more: Thank you for contributing, much appreciated!!! :) ❤️**</div>
