## Release History



### 6.1.1 ( 2026-12-22 )
- [x] Dependency update. Ask-for-promise@3.2.2;
- [x] Dependency update. Dt-toolbox@8.1.4;



### 6.1.0 ( 2026-10-19)
- [x] Dependency update: @peter.naydenov/dt-queries@2.0.0;



### 6.0.0 ( 2026-10-17)
- [x] Breaking: Dependency update: dt-toolbox@8.1.3. The built-in `walk` dependency is now `@peter.naydenov/walk` v7: in walk callbacks, `return IGNORE` must become `return IGNORE()`. See `Migration.guide.md`;
- [x] Breaking: `exportState()` keeps Date and RegExp values as plain values in the model. Before, they were `{ __dtSentinel__ }` objects. A snapshot passed in memory restores them as before, but a snapshot sent through `JSON.stringify` now comes back with a date string and an empty object for a RegExp. Snapshots exported by 5.x still import correctly;
- [x] Breaking: CommonJS types. `require` now resolves to `dist/types/main.d.cts` with `export =`, which matches `module.exports = Fsm` in `dist/fsm.cjs`. Named types are on the namespace: `Fsm.FsmDefinition`. Before, CommonJS consumers got the ESM types, so `require(...).default` passed the type check but was `undefined` at runtime. Checked with `@arethetypeswrong/cli`: node10, node16 (CJS and ESM) and bundler pass;
- [x] Fix: `debug: true` threw "global is not defined" in browsers. The machine is now exposed as `globalThis.debugFSM`;
- [x] Fix: State-data keys with RegExp special characters (e.g. `'a(b'`) no longer throw. Fixed by dt-toolbox 8;
- [x] Performance: dt-toolbox 8 makes the machine faster: constructor ~1.9x, `update` ~1.4x, `extractList` ~1.8-2.7x, `exportState`/`importState` ~1.9x, `reset` ~4.6x. Each machine keeps about half the memory (200-item state data: 765 KB → 377 KB);
- [x] Dependency update: dt-queries@1.1.8;
- [x] Dependency update: ask-for-promise@3.2.1;
- [x] Package: A `files` list in `package.json` replaces `.npmignore`. The coverage report, `rollup.config.js`, `blueprint.md` and `README_v.4.x.x.md` are no longer published (tarball 79 KB → 39 KB);
- [x] Package: `prepublishOnly` runs the tests and the type tests, then builds the bundles;
- [x] Tests: Regression tests for debug mode without `global` and for keys with special characters. 29 → 31 tests. The CommonJS type test also covers `import Fsm = require(...)`;



### 5.3.0 ( 2026-10-09)
- [x] Rewrite a jsdoc comments;
- [x] Install a typescript for building a d.ts files;
- [x] Update the package.json to export the types;
- [x] Skill was created;



### 5.2.11 ( 2026-09-26)
- [x] Dependency update: dt-toolbox@7.5.1;



### 5.2.10 ( 2026-09-03)
- [x] Dependency update: dt-queries@1.1.6;



### 5.2.9 ( 2026-09-01)
- [x] Dependency update: dt-toolbox@7.5.0;



### 5.2.8 ( 2026-08-24)
- [x] Dependency update: dt-toolbox@7.4.9;
- [x] Dependency update: dt-queries@1.1.5;



### 5.2.7 ( 2026-07-22)
- [x] Fix: `_isAltValid` accepted any 2-element array (broken `forEach` — return value was ignored). Now rejects anything outside `[string, false]` before the chain action is registered;
- [x] Fix: `_updateStateData` (and `queryStateUpdate.js`) treated any object with a truthy `export` key as a dt-object, breaking patches like `{ export: 'csv-format', existing: 'after' }`. Now checks `typeof export === 'function'` — same fix applied to both files;
- [x] Cleanup: removed stale `src/queryStateUpdate.js` (exported but never imported — duplicated logic from `_updateStateData.js`, and not part of the rollup bundle);
- [x] Tests: +10 regression tests (8 for `_isAltValid`, 2 for export-detection). 19 → 29 passing, no regressions;
- [x] Cleanup: removed `probe-bugs.mjs` scratch file;



### 5.2.6 ( 2026-07-21)
- [x] Dependency update: ask-for-promise@3.2.0;
- [x] Dependency update: dt-toolbox@7.4.8;
- [x] Dependency update: @peter.naydenov/dt-queries@1.1.4;


### 5.2.5 ( 2026-05-11)
- [x] Dependency update: Ask-for-promise@3.1.1;



### 5.2.4 ( 2025-11-12)
- [x] Dependencies update: @peter.naydenov/dt-toolbox@7.4.5;
- [x] Dependencies update: ask-for-promise@3.1.0;



### 5.2.3 ( 2025-02-17)
- [x] Dependencies update: @peter.naydenov/dt-toolbox@7.4.4;



### 5.2.0 ( 2024-02-04)
- [x] Dependencies update: @peter.naydenov/dt-queries@1.1.0;
- [x] Dependencies update: dt-toolbox@7.4.2;
- [x] Dependencies update: ask-for-promise@2.0.3;
- [x]  Folder 'dist' was added to the project. Includes commonjs, umd and esm versions of the library;
- [x] Package.json: "exports" section was added. Allows you to use package as commonjs or es6 module without additional configuration;
- [x] Rollup was added to the project. Used to build the library versions;
- [x] Dev dependencies update. Chai@5.0.3;
- [x] Dev dependencies update. C8@9.1.0;



### 5.1.2 ( 2023-10-29)
- [x] Dependencies update: @peter.naydenov/dt-queries@1.0.3;



### 5.1.1 ( 2023-10-26)
- [x] Dependencies update: ask-for-promise@1.4.0;
- [x] Dependencies update: dt-toolbox@7.3.0;



### 5.0.0 ( 2023-09-16 )
- [x] Machine description `table` was renamed to `behavior`;
- [x] All default dependencies are available on top level: Fsm.dependencies;
- [x] stateData is a dt-object(uses dt-toolbox library);
- [x] Transition functions have different arrangement of arguments;
- [x] Transition functions can receive multiple data arguments(single is still the preference);
- [x] Transition functions can update only defined stateData fields. Not defined data-segments or properties will be ignored;
- [x] Method `exportState` returns an object with two properties: `state` and `stateData`. `state` is a string. `stateData` is a DT-model. Method `importState` expect exact same object as argument;
- [x] Method `importState` will filter the imported stateData to only predefined fields;
- [x] Transion result.command was removed permanently from the code. Was depricated in version 4;
- [x] Internal fsm data is hidden. Only public methods are available;
- [x] Changes in stateData can be provided as standard javascript object, DT-model or dt-object. Automatic detection is implemented;
- [x] Method `fsm.extractList` will return a list of requested stateData properties;
- [x] Method `extractList` is available as argument in transition functions.






### 4.0.1 ( 2022-11-16)
- [x] Walk was removed. Generates a lot of problems with objects in stateData(HTMLElement, Date, URL). StateData is using a shallow copy. Developer should take care of immutability himself;




### 4.0.0 (2022-11-15)
- [x] The library become a ES module;



### 3.0.0 (2022-10-14)
- [x] Dependency "@peter.naydenov/walk" was upgraded to version 3.0.0;



### 2.2.4 ( 2022-05-27 )
- [x] New dependency was added - walk ("@peter.naydenov/walk");
- [x] "Walk" is loaded by default in fsm dependency object;
- [x] "Ask-for-promise" is loaded by default in fsm dependency object;
- [x] Deep copy for stateData on each update with "walk" library;



### 2.2.3 ( 2021-04-02 )
- [x] Fix: Duplicated update callback if logic contain a chainAction;



### 2.2.2 ( 2021-03-26 )
- [x] Internal code refactoring; 
- [ ] Bug: Duplicated update callback if logic contain a chainAction;



### 2.2.0 (2019-01-20)
- [x] Fix: Cached transitions are starting before callback functions for already executed transitions;
- [x] New method 'ignoreCachedUpdates()'. Ignore all cached updates;



### 2.1.0 (2019-01-19)
- [x] Export fsm state as an object - externalState;
- [x] Import externalState;
- [x] Lock updates during update process execution;
- [x] Prevent simultaneous updates;
- [x] Cache new updates during update process execution;
- [x] Execute cached updates in a row;
- [ ] Error: Cached transitions are starting before callback functions for already executed transitions;



### 2.0.0 (2018-12-01)
- [x] Transition function could contain asynchronous code;
- [x] Chain-actions in **transaction conditions** (Optional);
- [x] Chain-actions are possible on **positive** and *negative* transition-end;



### 1.0.0 (2018-11-21)
- [x] FSM;
- [x] Set FSM external dependencies;
- [x] Chain-actions by using `command` in transition response object;
- [x] Internal state flags and values with stateData;


