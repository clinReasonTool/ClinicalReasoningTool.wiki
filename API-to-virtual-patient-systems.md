Communication between a VP system and the clinical reasoning tool are required for:
the initialization and update during the VP session and the display of session or overall results.
An exemplary implementation between a VP system (CASUS) and the tool has been implemented as follows:

### 1) Initialization and update during the VP session
The following query parameter are posted from the VP system to the tool, which is opened in an iframe:
* locale = en/de (locale of navigation elements, depends on browser locale)
* script_locale = en/de (locale of script elements, depends on language of VP)
* stage = 1..x (where e.g. on which card) in the VP is the learner currently
* userid_ext (a unique anonymized identifier of the learner)
* uid (a uinique identifier of the VP / session currently opened)
* ts (timestamp to avoid any caching issues)

An example is available at [http://crt.casus.net](http://crt.casus.net) (Democourse)