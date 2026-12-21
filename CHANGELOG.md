# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.10.1] - 2026-12-21

### Fixed

- `spec apply` takes over the default view of a table it creates ("Active <plural>") when a spec view has that name; before, it added a second default view with the same name, and the next `spec plan` showed the view as an `update`.

## [1.10.0] - 2026-12-21

### Added

- `dv data` profiles have `lookupKeys`: a lookup to a unit, a unit group or a currency is written as the values of its key (`{ isocurrencycode: NZD }`) and found in each environment, so one data file works everywhere.
- `dv data import` follows the metadata for what a create and an update write, and warns for a column that an update cannot change.
- The schema `data-profile.schema.json` has `lookupKeys`.

### Fixed

- `dv data metadata --check` reports a metadata file of `product` or `productpricelevel` as out of date until `dv data metadata` is run again.
- `dv data export` and `dv data import` of `productpricelevel` no longer select `productidname`, which Dataverse refuses.
- `dv data import` sets the state of a new product, which Dataverse creates in Draft.
- `dv data import` leaves `statecode` out of a create when the metadata says it is not valid for a create (a price list).
- `dv plugin unpack` writes the `Configuration` of a step as `<Configuration>`, as an export does; before, it wrote `<CustomConfiguration>`, which a solution import ignores, so the step arrived with an empty configuration.
- `dv plugin register` no longer times out on a large assembly: it sends the assembly, each type, each Custom API and each step with its images in its own small change set, as many at the same time as Dataverse recommends, and a request waits up to 900 seconds (or `--timeout`), not 120.
- When a change set of `dv plugin register` fails, only that change set is undone; the error gives the number applied, and a second run completes the registration.

## [1.9.0] - 2026-12-17

### Added

- New command `dv plugin unpack <file.dll> --folder <src>` writes a built plug-in DLL, its plug-in types, its steps with their images, and its Custom APIs into an unpacked solution folder as `pac` does, offline: the assembly id comes from `[assembly: PluginAssembly(Id = "...")]` or `--assembly-id`, each plug-in type id from `[PluginType(Id = "...")]` on its class, and each step, image and custom message id from `[PluginStep]`, so the code is the source of each id: none is derived, the ids are the same in each environment, and no data file is in source control. The files are as an export writes them: the images of a step in name order, no description for a Custom API parameter whose attribute gives none, and `<SolutionPluginAssemblies />` and `<SdkMessageProcessingSteps />` in `Customizations.xml`, without which the import skips the assembly and fails on its first Custom API. `--assembly`, `--steps` and `--apis` write only those parts.
- New command `dv plugin prune --manifest <inspect.json>` deletes from an environment the plug-in types that a DLL no longer has (`--types`, before the import) and the steps and images that it no longer declares (`--steps`, after the import), in one change set, with mode `full` and a confirmation (`--yes` in a pipeline, `--check` to review).
- New command `dv plugin version <file.dll> --folder <src> --build <n>` sets the version of a plug-in solution: the installed version when the environment has the same DLL, so that the deployment skips it, and `<major>.<minor>.<build>.0` when it does not. It also writes the version file of the solution.
- `dv plugin prune` unbinds a Custom API whose plug-in type is gone or renamed before it deletes the type, so the import binds the API to its new class in the same deployment; it changes nothing else of the API. It first removes an unmanaged layer of a managed Custom API (a change made in the environment), which would keep the type. `--steps` binds a Custom API that is still not on the type of its class.
- `dv plugin inspect` shows the `classes` of the DLL, the `id` of each image and the `messageId` of a step, which `dv plugin prune` reads.
- New `PluginStep` properties `PreImageId`, `PostImageId` and `MessageId` in `PluginRegistration.cs`: `dv plugin unpack` needs an id on each image and the `sdkmessageid` of a message other than Create, Update, Delete, Retrieve and Associate, and `dv plugin register` creates an image with its id.
- New attributes in `PluginRegistration.cs`: `[PluginType(Id, FriendlyName, Description)]` on a plug-in class and `[assembly: PluginAssembly(Id)]`. `dv plugin inspect` shows them, `dv plugin register` creates a new plug-in type with that id, and `dv plugin prune` lists a renamed class that keeps its type id in `renamed`: Dataverse cannot rename a plug-in type, so prune deletes the old type before the import, and the import makes it again with the same id and the same step ids.

### Fixed

- `dv plugin register --solution` adds a Custom API, parameter, property or step that exists but is not yet in the solution; before, Dataverse refused it ("DoNotIncludeSubcomponents can not be set to true on non Entity root") and the steps were not registered.
- `spec apply` adds an unchanged web resource, choice, security role, dashboard or app to its solution without the same error.

## [1.8.0] - 2026-12-17

### Added

- An app spec's model-driven apps can have Power Fx command bar buttons (`apps[].commands`) on a table's form, grid, sub-grid or associated grid: `spec apply` writes them and their command library, `spec plan` shows a changed formula or button as an update, `spec from-solution` reads them back, and `spec preview` shows them.
- A command bar button can run a JavaScript function of a web resource (`"onSelect": { "library", "function", "parameters" }`); an app whose buttons are all JavaScript gets no command library.
- A command bar button's `icon` can be an SVG file next to the spec or `{ "webResource": "<name>" }`, and `spec validate` warns about an icon name that the model-driven client does not draw (it shows the puzzle piece).
- `spec build` and the new `spec icons` write a default icon file (`icons/ppdo-default/<name>.svg`, a coloured line icon with no box for the kind of table, else a table of rows; `"defaultIcons": "boxed"` in `solution` gives a white emblem on a coloured tile) for each table the spec creates, and each app navigation item of a custom table or a dashboard, that has no `icon`, and name it in the spec, so the app never shows Dataverse's puzzle-piece icon.
- `spec validate` and `spec plan` warn about a table or navigation item with no icon, and `spec preview` shows its default icon with a preview note; plan and apply use only the icons the spec names. `"icon": false` keeps a table or item without one, and `"defaultIcons": false` in `solution` turns the defaults off.
- A structured main form can show a quick view form of the row a lookup points to (`{ "quickView": "<form>", "table": "<target>", "lookup": "<column>" }`). `spec from-solution` writes a quick view control of the source as this item when the quick view form is in the solution, and `spec preview` shows its fields.
- A main form can be the `default` form of its table: apply gives it order 0 and the table's other main forms in the spec that give no order 1, so the app opens it instead of the generated "Information" form. `spec preview` opens forms in their `order`, and shows only the main forms an app's `forms` list names.
- `spec prune --out <file>` writes the plan file of the prune (`operation: "prune"`, each removal with an estimate), and `--events <file>` writes the plan and then each removal while prune runs, so `spec view` shows the removals before the confirmation and follows the prune live, as it does for an apply.
- An app's `views`, `forms` and `charts` can name a platform component by its `id` alone (`{ "id": "<guid>" }`, with `table` and `name` as an optional description), such as the All Accounts view or the account card form, which have the same id in each environment. `spec from-solution` writes each view, form or chart of a source app that the spec does not hold this way, with the table and name from the solution's `MissingDependencies`, instead of leaving it out of the app.

### Changed

- `spec apply` saves the quick find views of a run in one import of the spec's solution (in batches of `--import-batch`), not one import each. If the import fails, apply saves them one at a time.
- `spec apply` reads the system job of its own solution imports (lookups, many-to-many relationships, quick find views, PCF controls, passthrough folders) every 1 to 3 seconds instead of every 3 to 15, so it no longer waits up to 15 seconds after an import has finished.

### Fixed

- `spec plan` no longer shows a security role as an update that removes the six knowledge article attachment (`msdyn_kbattachment`) privileges that Dataverse gives every new role; `spec from-solution` leaves them out of a role, as it does the SharePoint ones.
- `spec preview` updates the row with the same `key` when a later data block for the table gives it again, as `spec seed` does, instead of showing it twice.
- `spec preview` view filters match a Status, Status Reason or choice column by its value (`statecode eq 0`), and a Yes/No column by 1, 0, true, false, yes, no or its own labels; a data row can also give a choice by its value.
- `spec preview` runs the relative date filters `yesterday`, `tomorrow`, `this-week`, `last-week`, `next-week` (weeks start on Monday), `this-month`, `last-month`, `next-month`, `last-year`, `next-year`, `last-seven-days`, `next-seven-days` and `next-x-`/`last-x-weeks` and `-months`, and a condition it cannot run no longer makes an `or` match every row: it is left out of its group and still listed in the preview notes.
- `spec validate` reports a quick view form with more than one tab, a tab of more than one column, a section of more than one column, a timeline or a custom control, which Dataverse refuses at apply; `spec preview` shows a quick view's sections stacked in one column, with their labels and sub-grids.
- `spec apply` creates a table whose spec secures a column (`secured: true`): Dataverse refuses a new table with a secured column ("An unexpected error occurred", 0x80040216), so apply creates the table and its columns unsecured and then secures those columns. A new column on an existing table is also created and then secured.
- `spec plan` no longer shows a change on a card form whose saved XML has empty cells after the last control (Dataverse gives a new table's card form a footer of four cells with three controls).
- `spec apply` puts a new column on an existing form in one run: Dataverse can leave a column it created a moment ago out of the table's metadata for some seconds, so the form step failed with "fields not on <table>" and the publish with "... doesn't contain attribute with Name = ...", and only a second apply finished. Apply now reads the columns again past the metadata cache (`Consistency: Strong`), waiting up to about 30 seconds, before it refuses a form, and publishes again (after 10, 20 and 30 seconds) when the publish does not find a column yet.
- `spec plan` and `spec apply` add the Activities table (`activitypointer`) to a model-driven app that names it in its `tables` or navigation, with a solution import of the app, as the Web API cannot add it; before, they skipped it and the plan said `ok`.
- When an app has the Activities table and the spec no longer names it, the plan shows the removal, and apply gives an error when Dataverse refuses it.
- `spec from-solution` keeps the Activities table in an app's `tables` when only a sub-grid of a form also names it.

## [1.7.0] - 2026-12-10

### Added

- `dv data import`, `dv data delete` and `dv data export` take `--profile <name>` to select an import profile; it is required only when the folder has more than one profile.
- `dv data export --only <table> --columns <a>,<b>` adds columns to a table, also for the first export of a new table.
- The `dv data app` page can add a column, remove a column (with its overlay values and its column rules in the profiles) and add a table; Add column warns when a profile would clear the new column in the environments.
- An app spec `referenceData` entry can be `{ folder, profile }`, to import a folder with more than one profile.

### Changed

- **Breaking:** the reference-data folder of `dv data` has a new format, with data files that hold only records and import profiles that give the rules; the old format (`schema/` and `data/`) is not read, so convert an old folder one time.
- **Breaking:** a data file of `dv data` starts with a schema header (`schema.columns`) that gives the columns the export writes, in their order, with the records under `records:`; a record folder has `.schema.yaml`, `--columns` adds to the header, `convert` writes it, and the app has Edit columns and Write schema headers (a file with no header is still read).
- **Breaking:** an import profile has version 2: `defaults` gives the rules of each table, and each table under `tables` gives only the rules that are different (`delete: mirror` and `bypass: all` are short forms). A profile of version 1, with the tables in groups, is refused; the Settings area of `dv data app` converts it with Convert, and keeps the rules of each table and the comments.
- The `dv data app` page has two areas, Data and Settings, with an area switcher at the bottom of the site map; Settings edits the import profiles (defaults, one grid of the tables with the rules of each, column rules, relationships), the overlays and environment files, and syncs the metadata.
- The Changes page of `dv data app` lists the changed profile, metadata, overlay and environment files with their diff, next to the records, and one commit can include both.
- `dv data app` takes `--env` to select the environment that Sync metadata and Read new tables offer first.
- The JSON Schema of `dv data` is now `schema/data-profile.schema.json`, for the import profiles, in place of `reference-data.schema.json`.
- `dv data convert` writes the new folder format and the profile `profiles/default.yaml`.
- `dv data import` leaves out the overlay files of a table that the profile does not name, as it does for `--only`.
- A record that `dv data app` deletes while a profile is not valid goes to the deletion log, with a warning, as its delete mode is not known.
- `project init` writes the `.gitattributes` line for the files of file and image columns at `reference-data/files/` (template version 3).

### Removed

- `dv data init` is removed, because a folder has no schema files.
- `dv data configure` is removed: its profile editor is the Settings area of `dv data app`.
- The `dv data` settings `perEnvironment`, `layout`, `files.name` and the column `file` are removed; an environment file or a folder of record files is the setting.

### Fixed

- `dv data app` opens a large reference-data folder much faster, and its Changes page no longer runs git one time for each changed file: it reads each data file one time, and uses fewer runs of git.
- A save in `dv data app` no longer reads each data file of the folder again: the form of a large folder no longer shows "Unsaved" for seconds after the save, or asks to discard changes that are already in the file.
- The messages of the form and the grid of `dv data app`, for example the message of an overlay, show all their lines.
- The help of `dv data app` gives the defaults of an import profile, not its groups.

## [1.6.0] - 2026-12-05

### Added

- An app spec can have a `removed` section, the removal manifest: one entry for each table, column, key, many-to-many relationship, choice, view, form, chart, dashboard or web resource that left the spec on purpose. `spec plan` shows each one the environment still has as `remove`, and the new command `spec prune --manifest` removes them, in reverse dependency order, with mode `full` and a confirmation (`--yes` in a pipeline, `--check` to review). `spec apply` still never removes.
- `spec plan` shows an element that is as the spec says but not in its solution as `update` with the detail `add to solution`, and `spec apply` adds it with `AddSolutionComponent` and changes nothing else.
- `spec plan` compares the menu label (`displayName`) of a many-to-many relationship, and `spec apply` updates it.
- `spec plan` and `spec apply` download a web resource, plugin assembly, plugin package or PCF control resource only when its `modifiedon` changed since an earlier plan, and skip the export of a passthrough entry whose source has not changed since the environment last matched it; `--full` compares each one again.
- `spec apply --jobs <n>` writes up to n web resources or environment variables at a time.
- `spec from-solution` lists each element, attribute and text of a source file that it reads but that no file uses as an `unread-part` gap, named by its tag path; `--strict` needs an accepted-gaps entry for each one, and a name can end with `*`.
- `spec plan` and `spec apply` read the parts of the environment side by side, and the flows, processes, security roles, apps and PCF controls of a spec in parallel, at most 16 requests at a time.

- `spec from-solution --verify` builds each view, form and dashboard again from the spec and compares it with the source, with no environment, and exits 2 when one differs.
- `spec from-solution` lists each source file that it does not read as an `unread-source` gap and each component of another publisher as a `prerequisite` (counted apart), and `--strict` exits 2 when a gap is not in the accepted-gaps file (`--accepted-gaps <file>`).
- The JSON Schema of an app spec ships as `schema/app-spec.schema.json` and in the release repository, and a spec can name it in `$schema`. `spec validate`, plan and apply warn of each key that the format does not have, with its path; a later release refuses such keys.
- A file of a many-file app spec can name its `layer`, and `spec plan --layer <name>` and `spec apply --layer <name>` run only the steps of those layers; a step that needs a step of a layer left out is `missing`, with the layer named.
- Charts, dashboards and security roles in an app spec can have an `id`: apply finds and creates each one with it, a new name with the same id is a rename, and one with the spec's name and another id is `missing`. A site map area, group or item can give its own `id`, and raw form XML can name a spec role as `{{role:<name>}}`.
- `spec from-solution` writes the id of each view, form, chart, dashboard and role (but for the default views and forms of a new table) and the site map Ids, so each build environment gets them with the same ids.
- An app spec can be many files: `include` names glob patterns of more spec files whose sections are added to the main spec, and a raw XML body can be `{ "file": "<path>" }`. `spec validate` gives each problem with its file and the path in that file, and a plan file's `specHash` covers every file.
- `spec from-solution --split table` writes a file per table (with its views, forms and charts) and `--split solution` a file per solution, with raw XML in XML files.
- An app spec can name `sourceRoots`: folders outside its Git repository (a sibling checkout) that builds may use.
- A passthrough entry runs after the spec's flows, connection references, tables, columns, apps and web resources that its components name (a canvas app's `.meta.xml`, and `MissingDependencies` in `Solution.xml`), and one that is in neither the spec nor the environment makes the entry `missing` with its name in the plan, instead of a failed import during apply.
- `spec apply --dry-run` now shows the plan and every request apply would send, step by step, with the publish, and writes nothing (it used to stop at the first write and report a failed step).
- `spec plan` orders each step after the elements it names (a form after its libraries, columns and the views and charts its XML names, a flow after its connection references, data after the keys), and keeps the order it had as the tie-break.
- A `missing` step no longer stops `spec apply`: apply runs every step that does not need it, ends `partial` with the `missing` and `blocked` steps listed, and exits 2. A flow that should be on whose connection reference is not bound is created off, with a note, instead of being `missing`.
- An app spec table can have `statusReasons` and `stateLabels`: apply adds the Status Reasons a table lacks, renames them and its states, and sets their colours, and `spec from-solution` writes them from the source instead of dropping them.
- `spec plan --out <file>` writes a plan file (each step with an id, the fields that change and an estimate of its time), and `spec apply --events <file>` writes each step to a file as it runs.
- `ppdo-cli spec view` shows a plan file in your browser, with a drill-down by table to each change, and follows an apply live from its events file, measured against the plan that apply started from. `--events <folder>` follows the newest events file in the folder, so the page moves on to a run that continues one that stopped.
- `spec view` shows each source build and each part of the environment read as they run, and then the plan or the apply, from the events that `spec plan --events` (new), `spec apply --events` and `spec build --events` (new) write; it also waits for a plan file that does not exist yet.
- An app spec main form can list the relationships its Related menu shows (`related`, each with its own label if given): the form hides every other relationship of the table and the process items.
- An app spec navigation item can name the privileges a user needs to see it (`privileges`), as the site map's `Privilege` elements.
- `spec apply` creates one-target lookups and many-to-many relationships in batches of 100 through one import of the spec's solution, which is about ten times faster than one Web API request each. The import holds each table without its metadata, so it does not change the table (also for an existing table such as account). `--import-batch <n>` sets the batch size, and `0` sends each to the Web API. If an import fails, apply creates those steps one at a time, and the events file has an `import` line for each import.

### Changed

- The plan file of `spec plan --out` gives typed changes (each field with what it is and will be) for global choices, web resources, PCF controls, plugin packages, environment variables, connection references, flows, processes, security roles, settings, views, forms, charts, dashboards and apps too, so `spec view` shows them; a security role gets one change for each privilege, an environment variable's value only what it will be, and a view, form, chart, dashboard or app names the part that differs (for example a view's query or columns, or an app's navigation); a reference-data step gives how many records of each table it creates and updates and how many links it adds, and a passthrough step each component it creates or updates.
- `spec plan` compares more: it reports a key whose columns differ, a many-to-many relationship whose intersect table differs, a table whose ownership or activity kind differs or that has notes or activities the spec turns off, and a web resource whose type differs as `missing`, and `spec apply` turns on a table's notes and activities and updates a web resource's display name and description.
- `spec from-solution` sorts each list of the spec by name and writes no solution versions unless you give `--versions`, so a new export of the same solutions gives the same spec.
- `spec validate` now prints every problem as JSON (`valid`, and `problems` with the path, file and message of each) before it exits 2, and a valid spec's summary gives the size of each section in `counts`.
- The help of `spec apply` gives the whole step order and what apply does to choices.
- A `spec apply` step that takes privileges from a security role or components from an app is marked `removes` in the plan and runs only with the new `--allow-remove`; without it, apply runs the rest and lists the step in `held`.
- `spec plan` no longer builds source projects unless it has `--build`: it uses the outputs of `spec build`, and stops with that command when one is stale.
- A build path or input must be in the spec's Git repository or in `sourceRoots`; a path through a symbolic link, and a `file` build of a file that Git ignores, are refused.
- The first time ppdo-cli runs a spec build, and when its command changes, a person approves it at a terminal, or with `ppdo-cli approval grant` when an agent runs the command.

### Fixed

- `spec preview` and `spec view` no longer abort Node on Windows when the spec folder is reached by a short (8.3) name, such as a temp folder under a long user name; they watch the real path.
- `dv data import` creates a record that is inactive in its data file as active and then sets its state in a new last phase, so a table that refuses an inactive status in a create (`0x80048408`) no longer stops the import; a state that could not be set is a `state` failure, and the next import sets it.
- `spec plan` no longer shows a form as an update after someone saves it in the form designer: an empty header or footer, `headerdensity` and the default display rule (order 0, fallback, everyone) that the designer adds count as no difference.
- `spec apply` no longer leaves a form, view, chart, dashboard or app with no name label when it clears its description (as it did on the first update of each new table's main form), which made a managed import of an export of the solution fail with "Attribute 'name' cannot be NULL"; `spec plan` shows such a form, view, chart or dashboard as an `update` (`nameLabel`), and `spec apply` repairs it.
- `spec from-solution` gives a second plugin, plugin package or PCF build of a project whose name starts with a digit a build name that starts with a letter, so `spec validate` accepts it (it gave `1abc-plugins-2`).
- `spec apply` gives a metadata create 5 minutes and the publish 15 minutes instead of the 2-minute socket limit, takes a create that timed out as done when the environment has it, and publishes the PCF controls of a run once instead of once for each control.
- When the update of an active classic process fails, `spec apply` turns the process on again, and a failed role or app step now names the request that failed.
- A column's new label now shows in the plan for the generated forms that show the column, so one apply reaches an all-ok plan after a rename.
- Before configuration data, `spec apply` waits until each alternate key it created is active.
- `spec apply` now finds a classic process by its workflow id and a cloud flow by its id, so two processes, or two flows with ids, can have one name; validate refuses two flows with one name unless each has an id.
- `spec apply` now publishes what it changed when a later step fails, so a run again ends published. `--publish-all` publishes each part of the spec, for an environment that `--no-publish` or a failed publish left unpublished, and the output lists `unpublished` when nothing was published.
- `spec from-solution` now merges the form changes of a later solution (`solutionaction` Added, Modified, Removed) onto the full form of an earlier one, as the solution import does, so a layered form is whole in the spec and no longer fails apply.
- Apply no longer refuses a raw form, or a form the environment has, that holds a control id more than once, which Dataverse accepts (some Microsoft and exported forms have them).
- A form that a raw form names (a quick view control) is now created before it.
- The form check now finds a column whose logical name has capitals (such as `msdyn_agentType` on systemuser), which it reported as not on the table.
- A passthrough folder whose file holds several components (such as `Templates/EmailTemplates.xml`) now imports with the root component of each, found by the id the file gives it.
- A raw form whose display conditions name a security role by its role template id (as an exported form does) is now written with the environment's role id, so the next plan shows it as `ok` instead of changing it again.
- Apply now creates charts before forms, so a raw form can show a chart of the same spec.
- A form built from the spec now gives each tab, section and cell its own id, also when a section has no name or another form of the table (a quick view, card or quick create form) has the same name. Dataverse keeps one label for each id, so such forms took each other's labels.
- `spec plan` accepts either label on a tab, section or cell that two raw forms of the spec share by id (a form and its copy in the source), and treats an empty element written as `<x></x>` or `<x />` as the same, so these forms no longer show as changed after each apply.
- Apply leaves out a custom control for no form factor (`formFactor="-1"`) from a raw form, as the solution import does: the Web API refused the form with it.
- A raw XML reference to a spec form with an `id` now uses that id, so it works before apply publishes the form's new name.
- A form now names each sub-grid's relationship as the environment has it: Dataverse refused a form whose relationship name differed only in case.
- A raw form that holds only changes to a form no solution holds in full (a Microsoft form) now applies: apply merges the changes onto the form the environment has, and the next plan shows it as `ok`.
- A raw view whose nested grid shows another spec view now applies: the layout names the inner view as `{{view:<table>:<name>}}` (which `spec from-solution` writes), the plan creates the inner view first, and apply puts in its id in the environment.
- `spec plan` recognizes mixed-case relationship names after a solution import stores them in lowercase, so apply does not try to create them again.
- `spec plan` reports a `statusColors` label that a new table will not have as `missing`, instead of an update that apply could not make.
- The Status Reason step runs before the views, forms and data that name a Status Reason.
- `spec plan` puts a formula, calculated or rollup column after the computed columns of its table that it reads, so apply no longer fails with "isn't recognized" when one formula column uses another.
- `spec plan` reports as `missing`, instead of `ok`, a lookup that exists with other targets, a choice column that uses another global choice (or its own options), and a many-to-many relationship whose name links other tables, because apply cannot change them.
- `spec plan` reports a key on a table that the environment does not have, and that the spec does not create, as `missing` instead of `create`.
- `spec build` saves each build as it finishes, so when a later build fails, the next `spec plan` or `spec apply` builds only what is not done.
- `spec from-solution` gives the public views and the forms of an existing table (such as contact or task) their source id, so apply changes a managed view or form that the solution customised in place, instead of stopping on its name.

## [1.5.0] - 2026-12-03

### Added

- `dv data app` serves a local page in the look of a model-driven app to edit the records and links of a reference-data folder on their forms, and to commit only the records you select; it needs no environment and no sign-in.
- `dv data metadata` writes the metadata of each table of the schema to `schema/metadata`, so that `dv data app` and its checks work with no environment.
- The audit history of a record on the `dv data app` page is the git history of its lines and links.
- `dv data configure` can sync the metadata files and add existing tables from an environment that you select on the page, adds a table to an overlay or removes it, and adds or removes the file of a table for one environment (a copy of the default file, or one with no rows).

### Fixed

- `dv data configure` no longer runs out of memory when it saves a record of a large data file (tens of thousands of lines): the diff of the save compares only the lines that changed.

### Changed

- `dv data configure` is a new page in the look of the tables area of Power Apps, for the schema only: tables, columns, row filters (FetchXML or OData), import rules, relationships and overlays, with a diff and a commit of the changed files. It no longer edits records, runs the export or builds the import command (use `dv data app`, `dv data export` and `dv data import`), and it needs an environment only to sync the metadata or add a table.
- `dv data metadata` keeps each column of a table that the export can write, so that `dv data configure` adds a column with no environment.
- `spec preview` uses the shared model-driven components of `dv data app` (shell, command bar, grid, fields); it looks the same.

## [1.4.0] - 2026-12-01

### Added

- Plugin registration attributes can give each value as a named argument, for example `[CustomApi(UniqueName = "contoso_SplitCase", DisplayName = "Split Case")]`; copy `PluginRegistration.cs` from the `ppdo-cli-plugins` skill again to use it.
- `dv plugin inspect` and `register` stop with an error when a required attribute value is missing, or when a value is given twice with different values.

### Changed

- `dv plugin migrate` prints the attributes in the named form, with each argument on its own line.
- The `ppdo-cli-plugins` skill shows the named form as the preferred form; the constructor form still works.

### Removed

- `PluginRegistration.cs` has no version, and `dv plugin inspect` has no `attributesVersion`: ppdo-cli accepts the attributes of the current file, and ignores `PluginRegistrationInfo` in an older copy.
- `spec from-solution` also finds a Custom API that a `[CustomApi(UniqueName = "...")]` attribute defines.

## [1.3.0] - 2026-11-27

### Added

- The `from` of a team role link can be the default team of a business unit, `{ $businessunit.defaultteam: <business unit> }`, whose GUID is different in each environment.

## [1.2.0] - 2026-11-27

### Added

- A role link file can name a role, `{ $role: <name> }`, for a role whose GUID is different in each environment, such as System Administrator.

## [1.1.0] - 2026-11-27

### Changed

- `dv data import` lists each change in its output; `--limit` and `--all` have no effect and are not in the help.

### Fixed

- `dv data` accepts a unique identifier column other than the primary key, for example `team.azureactivedirectoryobjectid`, and exports and imports it as a GUID.

## [1.0.0] - 2026-11-25

The first version after the beta: ppdo-cli now follows Semantic Versioning and is published under the `latest` tag.

### Added

- `ppdo-cli dv data configure <folder>` serves a local page to edit a reference-data folder: schema files, records, overlays, environment files and links.
- The page checks each save with `dv data import` and runs `dv data export` after a preview.
- A Links view shows the many-to-many links of a table, where you can add and remove links.
- A schema with `columns: []` is a reference table: it has no data file, and the import skips, with a warning, a link to a record the target does not have.
- Served pages can collapse the navigation and the side panel.

### Changed

- `dv data convert` writes records as `dv data export` does, so the first export of a converted folder shows only real changes.

## [1.0.0-beta.8] - 2026-11-25

### Added

- `ppdo-cli config edit` serves a local page where you manage identities, groups, environments and the mode of each group: see what each mode permits, review the diff of `config.json` and the same changes as commands, and save; a save that lets agents do more waits for `ppdo-cli approval grant <id>` in a terminal, and a Sign in button confirms that a browser, Windows broker or PAT identity works.

### Changed

- The sign-in pages of `auth login` and the PAT page have the look of the other ppdo-cli pages, in light and dark.


## [1.0.0-beta.7] - 2026-11-24

### Added

- `ppdo-cli spec preview <file>` shows the app an app spec describes in your browser, in the look of Power Apps and without an environment: its site map, views over the spec's sample data, and main forms, reloaded when you save the spec.
- Errors that need a sign-in or a person now have a `next` object that says what to run and whether an agent or only the person may run it.
- Without a terminal, a change that lets agents write somewhere new now creates an approval request: you grant it with `ppdo-cli approval grant <id>` at a terminal, and the agent waits with `approval wait <id>` and runs its command again.
- Without a terminal, `auth login` for a PAT identity opens a browser page where you paste the PAT, so an agent can start the sign-in without seeing the PAT.
- `ppdo-cli project init` adds the lean project scaffold and Studio's config files (`<Name>.json`, `<Name>.studio.json`, `Environments.json`, `deployPackages.json`) to a repository, never overwriting a file.
- `ppdo-cli project add-solution` adds a Dataverse solution to a project: it finds or creates the publisher and unmanaged solution, clones the source, and writes the solution's entries in `<Name>.json` and `deployPackages.json` and its `.version` file.
- `ppdo-cli spec validate`, `plan` and `apply` build an app spec (a JSON file of choices, tables, columns, lookups, many-to-many relationships and alternate keys) into a Dataverse environment and its solution, creating only what is missing.
- `spec build` builds source-backed web resources and writes verified artifacts for `spec plan` and `spec apply`.
- `spec build` runs each `npm` or `command` build into an empty output folder, so a webpack build that skips unchanged bundles still gives every web resource, and then puts back the old files it did not replace.
- `spec apply` can create multi-select choices, email, URL and phone columns, polymorphic lookups, lookups that cascade deletes, and custom activity tables.
- An app spec can have `views`: `spec apply` creates them, or replaces their query and columns when they differ, with filters that use option labels and many-to-many links.
- An app spec can have main `forms` with a header (whose columns take the form's labels or their own), tabs, sections, sub-grids and the timeline; on out-of-the-box tables such as account and contact, `spec apply` makes a new copy of the main form and changes the copy, never the system form.
- An app spec can have system `charts` and `dashboards` of charts and lists: `spec apply` creates them, or replaces them when they differ.
- An app spec can give each new table, and each app navigation item, an SVG icon: `spec apply` uploads the icons as web resources and sets them.
- `spec apply` creates the app spec's publisher and unmanaged solution when the environment does not have them, and `spec plan` shows them as its first steps.
- `spec plan` and `spec apply` read the environment several requests at a time and read each thing once, and `spec apply` creates a new table's columns (all but lookups) in the request that creates the table; both report how many seconds each part took.
- An app spec can give column settings (required or recommended, auditing, Advanced find, column security, autonumber, choice and Yes/No defaults, Yes/No labels, decimal ranges), `bigint`, `image`, `file` and `customer` columns, lookup relationship names and every cascade, many-to-many intersect names, and table settings such as auditing and change tracking.
- An app spec can give a date column's behaviour, a text column's format, and a lookup's cascade per target, and names an icon's web resource after its path next to the spec (`icons/x.svg` stays `<prefix>_/icons/x.svg`).
- `spec apply` updates the labels and settings of the tables and columns a spec creates when they differ from the spec, and never changes a column's type.
- An app spec can hold a table's own quick find, lookup, associated, advanced find, offline and Copilot views, view ids, joins, OR groups, quick find columns, hidden and unsortable cells, cell icons and grid settings, and raw FetchXML and layout XML for a view the structured fields cannot hold; `spec from-solution` writes each view in the structured form when it gives the same view, and as raw XML otherwise.
- An app spec can hold quick create, quick view and card forms, form ids, form libraries and event handlers, the form order, tabs with columns, sections of up to four columns, hidden and unlabelled tabs, sections and fields, and raw form XML that names the spec's views, forms and charts; `spec from-solution` writes each form in the structured form when it gives the same form, and as raw XML otherwise.
- An app spec can hold web resources as static files or source-build outputs (`webResources`): `spec apply` creates or updates and publishes them before the forms.
- An app spec can hold environment variables (text, number, yes/no and JSON) with their default and current value: `spec apply` creates or updates them, and `spec from-solution` writes the publisher's variables.
- An app spec can hold security roles with a privilege depth per table and other privileges by name: `spec apply` creates each role and gives it exactly those privileges, and `spec from-solution` writes the roles in the source.
- An app spec can hold plugin assemblies built from source: `spec apply` registers the types, steps, images and Custom APIs that their registration attributes declare, and `spec from-solution` names the C# project of each exported assembly it can find.
- An app spec can register plugin packages (`.nupkg`) that a `dotnet` build packs: `spec apply` uploads the package when its assemblies differ, then registers the steps and Custom APIs of those assemblies, and `spec from-solution` names the project of each exported package.
- `spec build` builds .NET projects without the Git commit in the informational version, so a commit that leaves a plugin's source as it is does not change its assembly, and packs a plugin package again on each build.
- An app spec can hold cloud flows from their definition JSON and the connection references they use: `spec apply` creates or updates each flow and turns it on or off, `spec plan` compares the definition by content and stops a flow that should be on while a reference it uses has no connection, and `spec from-solution` points each cloud flow at its exported definition.
- An app spec can hold classic workflows, business rules and actions from their exported XAML and settings: `spec apply` creates or updates each one (an active one is turned off for the update and on again), and `spec from-solution` points each one at its exported files.
- An app spec can hold organization settings (`settings`): columns of the organization row, such as auditing and session timeouts, and the environment values of setting definitions; `spec apply` sets them through the Web API, and `spec from-solution` writes the setting values the solutions carry.
- An app spec can pass through folders of an unpacked solution that it does not model (`passthrough`), such as canvas apps, Dataverse search, AI skills and duplicate rules: `spec apply` imports them into the spec's solution, `spec plan` compares them with an export of that solution, and `spec from-solution` writes one entry per solution for those folders.
- An app spec can hold PCF controls built from source: `spec apply` imports a new or changed control into the spec's solution and publishes it, `spec plan` asks for a higher version when the bundle changed but the version did not, and `spec from-solution` names the `.pcfproj` of each exported control it finds.
- An app spec can define Custom APIs with their request parameters and response properties, each implemented by a plugin type of a spec plugin: `spec apply` registers them with that assembly, and `spec from-solution` writes the APIs that only the solution defines.
- An app spec can name `dv data` folders in `referenceData`: `spec plan` shows each one's plan as a `data` step and `spec apply` imports it after everything else, with `--overlay` and `--no-overlay`; `spec from-solution` lists each solution's `reference-data` folder and gives the `dv data convert` command for CMT data.
- `project init` writes `.gitattributes` lines that keep `dv data` YAML files LF and the files of file and image columns binary.
- An app spec chart can keep its own look (`presentationXml`); a dashboard can give its components' widths, heights, search, letter bar, view picker and header colour, or be raw XML; an app can give its security roles by name, its settings and exact lists of views, forms and charts. `spec from-solution` writes all of these.
- An app spec can build into several solutions: `solutions` lists the others, and each element can name its `solution`; `spec apply` creates missing solutions with their version and description, and `spec from-solution` puts each element in the solution that first defined it.
- An app spec can have formula (Power Fx), calculated and rollup columns: `spec apply` creates them after the columns they read and updates a definition that differs, and `spec from-solution` writes them, with the XAML of calculated and rollup columns in `formulas/` next to the spec.
- `spec apply` saves a table's quick find view through an import of the spec's solution, because Dataverse refuses a Web API update of a quick find view with its search columns.
- `dv view` checks a quick find view's query without its search placeholders, so a quick find on a number column no longer fails the check.
- `ppdo-cli spec from-solution` writes an app spec from unpacked solution source, reading a project's solutions in deployment order, with a gaps file for each part the spec cannot hold yet.
- `ppdo-cli spec seed` upserts an app spec's `data` rows by their key columns, with choice labels, lookups by name and many-to-many links, and changes nothing on a rerun.
- An app spec can have model-driven `apps`: `spec apply` creates each app and its site map, puts the spec's tables, forms and views in it, and reports the app checker's warnings.
- A new agent skill, `ppdo-cli-build`, tells agents how to turn a Figma mockup, Azure DevOps stories or a brief into an app spec and apply it.
- PAT identities can share a Windows Credential Manager target with a PAT Manager canvas.
- `ppdo-cli repo create` creates a repository on GitHub or in an Azure DevOps project and pushes its first commit, with `--preview` and resume after a failed step.
- GitHub environments (`env add --github <owner>`) and the `gh_cli` sign-in method, which uses the GitHub CLI's sign-in for github.com only.

### Changed

- ppdo-cli now reads the optional PAT Manager organization configuration from `%LOCALAPPDATA%\PatManager\config\organisations.json`.
- The `ppdo-cli-build` skill now lists the known limits of app specs and what to do for each, and the README says that `spec plan` runs build commands when the cached outputs are stale.
- The agent skill now has agents set up identities, read-only groups and environments, and start `auth login` themselves, while you finish each sign-in in the browser and raise each mode at a terminal.

### Fixed

- `spec validate` accepts Custom API parameter names with hyphens, as Dataverse does.
- `spec from-solution` and `spec plan` find a plugin package that Dataverse named `<prefix>_<PackageId>` from the project's `PackageId` without the prefix.
- `spec from-solution` keeps an environment variable's definition when a later solution only names the variable.
- `spec from-solution` writes the Custom APIs of a plugin package whose class binds them with `[CrmPluginRegistration("<name>")]`, also when the name is a constant, and leaves out those that `[CustomApi]` defines.
- `dv plugin register` no longer fails when a step names a table that does not exist yet; the plan says the table has no filter for the message.
- `skills list` marks a linked skill whose target is gone as `broken`, and a deleted copy as `missing`, instead of showing it as installed.
- `repo create` refuses Windows drive-relative paths such as `C:dir`.

## [1.0.0-beta.6] - 2026-11-23

### Added

- A `dv data` lookup value can be the expression `{ $expr: businessunit.root }`, which the import resolves to the root business unit of the target environment, in a data file or an overlay.
- `dv data` role links (`teamroles_association`, `systemuserroles_association`) keep the root role, which has the same GUID in each environment; the import links the copy of the role in the business unit of the team or user, and the schema needs no file for `role`.
- A `dv data` table with `perEnvironment: true` can have a data file for each environment (`data/tables/<table>.<environment>.yaml`) beside the default file, for records that are different in an environment.
- `dv data import --environment-name <name>` and `dv data delete --environment-name <name>` use the data of one environment: its overlay, if any, and its file of each table with `perEnvironment`.

### Changed

- `dv data export` writes the root role of each role link in place of the copy of the business unit; export such relationships again.

## [1.0.0-beta.5] - 2026-11-20

### Added

- `dv data import --write-upsert` updates the existing records of seed tables (`write: create`) for one run; with `--only`, only the tables of the list.

### Changed

- `dv data import` lists each existing record of a seed table (`write: create`) that is different from the file as `kept`, with its differences, and counts it in `kept`; it still does not write it, and `--check` does not give exit 6 for it.
- The import warns when a seed table has the delete mode `mirror`.

## [1.0.0-beta.4] - 2026-11-20

### Fixed

- `dv data` writes a date-only column with the behavior UserLocal as a date and time in UTC, so its date is no longer one day early in a time zone ahead of UTC; export such tables again.

## [1.0.0-beta.3] - 2026-11-19

### Changed

- A `dv data` overlay name can have upper case letters and `_`, so it can be the name of a pipeline environment, for example `Contoso_Test`.

## [1.0.0-beta.2] - 2026-11-19

### Added

- `dv plugin register` registers a plugin DLL from attributes on its classes in a development environment: assembly, plugin types, steps, images, Custom APIs with their parameters and properties, and workflow activities, with `--dry-run`, `--solution` and the part options `--assembly`, `--steps` and `--apis`.
- `dv plugin inspect` reads and checks the registration attributes of a plugin DLL, without .NET.
- `dv plugin migrate` prints registration attributes for classes that use spkl attributes, with the step ids of the environment.
- `dv plugin register` also reads spkl `CrmPluginRegistration` attributes, so a spkl project registers without code changes.
- The `ppdo-cli-plugins` skill gives agents the attribute class file (`PluginRegistration.cs`) and the procedures to set up, change and deploy plugin registrations.
- `dv data export` writes the configuration data of a solution as YAML files in a `reference-data` folder (one file for each table or for each record, many-to-many links, and the files of file and image columns), with `--check` to find out-of-date files. A record is identified by its GUID, and a lookup is the GUID of its target.
- `dv data import` makes an environment equal to a `reference-data` folder and writes only the differences, with a plan (`--check`) and `--overlay` for the values of one environment (also a GUID that is different in that environment). It creates each record with the GUID of the file, and it never deletes.
- `dv data delete` deletes the records and removes the links that the delete modes of the schema give, after a person types `delete` at the terminal, or with `--yes` in a pipeline; `--check` lists each delete.
- `dv data convert` converts a Configuration Migration Tool `data.xml` and its schema to a `reference-data` folder; it reads the metadata of the environment (reads only) for the schema names and order of many-to-many relationships, and leaves out, with a warning, columns that cannot be written and relationships to tables outside the CMT schema, so the first export needs no hand edits.
- A `dv data` schema file accepts a full CMT `<fetch>` document in `fetchXmlFilter` and uses the `<filter>` elements of its `<entity>`.
- `dv data export` keeps the records and links deleted in the source environment in a deletion log, `data/.deleted`, by GUID, for tables and relationships with the delete mode `manifest` or `mirror`; the log only grows, and `dv data delete` deletes the logged records and removes the logged links in the target.
- `dv data delete` continues after a delete or link removal that Dataverse refuses, and reports it in `failures`; `--delete-log-file <file>` writes each record and link that it deleted to a JSON file.
- `dv data init` adds a schema file for each table from the metadata of the environment.
- `dv data export`, `import` and `convert` keep the attachments of notes and email attachments (`annotation.documentbody`, `activitymimeattachment.body`) as files in `data/files`, not as base64 text in the YAML.
- A `dv data` schema file can set the path of each file in `data/files` with a file name pattern (`files.name` for the table, `file` for one column), for example `"{objectid.name}/{$filename}"`.
- `dv data export`, `dv data import` and `dv data delete` show their progress on stderr with `--verbose`, and `--log-file <file>` keeps the progress, the retries, the result and the error in a file.
- The `ppdo-cli-data` skill gives agents the `dv data` commands, the `reference-data` folder and file formats, overlays, deletes, errors and pipeline steps.
- `schema/reference-data.schema.json` describes the format of a `dv data` schema file, so an editor can check it and complete its properties.

### Fixed

- A `.ppdo-cli.json` that pins no environment (for example one with only a `plugins` section) no longer stops commands with "names no environment"; the search goes on up to the git root, then to the default.
- `env pin` keeps the other keys of `.ppdo-cli.json`, such as `plugins`, instead of writing only the pins.
- `env unpin` removes only the pins, and deletes `.ppdo-cli.json` only when nothing else is in it.

## [1.0.0-beta.1] - 2026-11-12

### Added

- The `pat` sign-in method signs in to one Azure DevOps organization with a personal access token.

### Security

- Child processes no longer get the environment variables that hold a client secret or a PAT.
- Azure DevOps tokens are no longer sent to a URL whose path uses `..` or `%2e%2e` segments to reach another organization.

## [1.0.0-beta.0] - 2026-11-12

First public release, on npm as `@ppdostudio/ppdo-cli`. Free to use under the ppdo-cli Free Use Licence.

### Added

- `ppdo-cli identity`, `group` and `env` set up accounts, groups with a safety mode, and the environments in each group.
- `ppdo-cli group discover` finds the Dataverse environments a group's account can reach.
- `ppdo-cli env use` sets the default environment, and `env pin` sets the environments for a repo.
- `ppdo-cli auth login|logout|status|token` signs identities in and out, and shows their sign-in status and tokens.
- A browser sign-in shows a sign-in ID in the terminal and on its pages, so several sign-ins at once can be told apart.
- `ppdo-cli whoami` shows which environment, mode and account each service uses.
- `ppdo-cli dv api` and `ado api` send any Dataverse or Azure DevOps request.
- `ppdo-cli dv query|get|create|update|delete|batch` read and write Dataverse rows.
- `ppdo-cli dv upsert|associate|disassociate` create or update many rows and link records.
- `ppdo-cli dv fn|action` call Dataverse functions and actions.
- `ppdo-cli dv history` shows who changed a record.
- `ppdo-cli dv metadata` reads and creates tables, columns, choices and keys.
- `ppdo-cli dv solution` lists, exports, imports and manages solutions.
- `ppdo-cli dv solution unpack|pack|clone|sync` keep solutions in source control without pac.
- `ppdo-cli dv publisher` lists and creates publishers.
- `ppdo-cli dv component` and `dv dependency` show a component's layers and dependencies.
- `ppdo-cli dv envvar|connref|connection` manage environment variables and connection references.
- `ppdo-cli dv workflow` lists cloud flows and other processes, turns them on and off, and shows flow runs.
- `ppdo-cli dv plugin` shows plugin registrations and trace logs, and turns steps on and off.
- `ppdo-cli dv job` follows system jobs.
- `ppdo-cli dv org|setting|team|role|user|access` show environment details, security and record access.
- `ppdo-cli dv view|form|webresource` edit views, forms and web resources as files.
- `ppdo-cli ado project|repo|pipeline|run` work with projects, repositories and pipeline runs.
- `ppdo-cli ado pr|wi` work with pull requests and work items.
- `ppdo-cli ado user|vargroup|environment|pool` look up users, variable groups, pipeline environments and agent pools.
- `ppdo-cli graph group` looks up Entra groups.
- `ppdo-cli skills` installs the agent skills into Claude Code or GitHub Copilot.
- `ppdo-cli commands` lists every command and whether it reads or writes.
- Three agent skills ship with the CLI: `ppdo-cli`, `ppdo-cli-dataverse` and `ppdo-cli-devops`.
- Each group's mode (`read-only`, `read-write` or `full`) limits what commands can change.
- `--dry-run` shows a request without sending it.
- `--env a,b` and `--group` run a read command against several environments.
- `--client-id` runs commands as an app (service principal) with no config.
- Output is JSON by default, or `-o ndjson|table|tsv`.
- The config is JSON, with a JSON schema for editors.
- `THIRD-PARTY-NOTICES` lists the open source packages bundled into ppdo-cli and their licences.

[Unreleased]: https://github.com/PPDOStudio/ppdo-cli-release/compare/v1.10.1...HEAD
[1.10.1]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.10.1
[1.10.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.10.0
[1.9.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.9.0
[1.8.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.8.0
[1.7.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.7.0
[1.6.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.6.0
[1.5.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.5.0
[1.4.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.4.0
[1.3.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.3.0
[1.2.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.2.0
[1.1.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.1.0
[1.0.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0
[1.0.0-beta.8]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.8
[1.0.0-beta.7]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.7
[1.0.0-beta.6]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.6
[1.0.0-beta.5]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.5
[1.0.0-beta.4]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.4
[1.0.0-beta.3]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.3
[1.0.0-beta.2]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.2
[1.0.0-beta.1]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.1
[1.0.0-beta.0]: https://github.com/PPDOStudio/ppdo-cli-release/releases/tag/v1.0.0-beta.0
