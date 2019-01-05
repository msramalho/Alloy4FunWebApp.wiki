### Completed Tasks
 * No more Eclipse
 * Hello Docker (api + mongo + meteor)
 * Imported meteor code into new instance
 * Fixed missing imports
 * Fixed installation guide for old version (with Eclipse)
 * Removed unused fonts
 * Improved Schema documentation
 * Removed unused html template for old homepage
 * Meta tags for <noscript> browsers
 * Meta tags for open-graph (sharing)
 * Removed unused images
 * Implemented `/validate` endpoint
 * Validation with visual feedback on line
 * Despite there being validation, the execution of a bad model fails gracefully, indicating a validation should be done.
 * .env file for production/deploy
 * configurable API endpoint from .env file
 * removed old challangeMode files and functions
 * removed unused css classes
 * syntax highlighting for `//SECRET`
 * configured linter
 * configured (untested) continuous integration with Cricle-CI requires repo owner to allow access of app to repo
 * copy to clipboard with correct number of buttons
 * copy to clipboard is working
 * Service had to iterate all previous instances to reach the desired one, thus no efficiency consequence comes from the new way of extracting and sending in response other than small increase in data transferred
 * configured tests for client as well with chromedriver (only server tests before)
 * found bug in command processing during execution
 * The number of fetched instances is configurable in meteor.
 * Instances are fetched all at once and become available in the clientside without need of further requests.
 * A performance issue was detected (but not fixed) with the library Cytoscape. The page gets slower and slower as new instances are rendered. There might be held references to old graphs preventing the gc from cleaning the old instances.
 * projection are working as well as multiple instances loading
 * Although not fixed, we found a bug derived from the fact that the service uses cache (and is therefore not state-less) that means that there can be no projection on shared instances (because the instance is statically saved and the cache is session specific)
 * if the number of instances is smaller than the default, the buttons will handle it
 * it is now possible to run a single command (confirmar com Daniel que não era antes)
 * optional update: links do not disappear on model code change, this can be changed back by uncommenting line 42 of EditorInializer (TODO: insert permalink)
 * model executions were not increasing the tree structure (no derived models created)
 * getInstances creates a single model derived from the previous one (or "Original")
 * removes sat from instance, given that only unsatisified instances are shareable (previous behaviour)
 * getInstances also saves sat if the execution led to a satisfiable model (no counter-examples found for the command) 
 * only exposing single Model, instead of all of them...
 * TDD for secret separation from Prof. Alcino's function (found a bug in the regex and updated code a bit)
 * Extensive tests for critical function (to separate public from secret code)
 * fixed security bug -> secrets only sent when private link is used
 * model schema now contains "original" for the inception Model which remains the same even after many derivations, so as to conserve the original SECRETs. If a user shares a model a new original is always considered from then on, but the derivationOf property remains because there is no consequence of this except better data for data mining purposes
 * even hidden commands are show to user, without loading secret code to frontend
 * getInstances evaluates code with secrets but registers model with secrets hidden (otherwise sharing would reveal secrets)
 * continuous integration
 * greatly simplified publications (single file and only necessary data)
 * sharing instances is working with new db schema
 * HTML cleanup for editor with bootstrap (unnecessary classes and ids, structure, ...)
 * 
 * 
 * 
 * 

## Future improvements
 * run and checks both say "Counter-example found" when run should only be "instance found"
 * improve SECRET separation to handle `//SECRET\n//comment\n/*other comment*/assert ...`
 * continuous deployment
 * fix eslint errors (after deciding which rules to apply)
 * Scaling ideas:
    * Defining indexes for mongodb
    * Check [docker swarm](https://docs.docker.com/engine/swarm/) for horizontal scaling of api service
    * good server for deployment
 * Did not change the following todos:
    * `// TODO: Allow choosing between multiple themes.`
    * `// TODO: This is broken. Must be fixed to permit block folding.`
    * `// TODO simular click na parte branca para limpar o checkBox`