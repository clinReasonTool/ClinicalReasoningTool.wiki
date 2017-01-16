Communication between a VP system and the clinical reasoning tool are required for:
the initialization and update during the VP session and the display of session or overall results.
An exemplary implementation between a VP system (CASUS) and the tool has been implemented as follows:

### 1) Initialization and update during the VP session
The following parameter are posted from the VP system to the tool, which is opened in an iframe:
<iframe id="crtframe" src="<PMW crplugin_url>?system_id=<PMW crsystem>&vp_id=<PMW crcase_id>&locale=<PMW brlocale>&script_locale=<PMW crlocale>&stage=<PMW crstage>&userid_ext=<PMW cruser_id>&vpsystem=<PMW crsystem>&uid=<PMW crsessid>&ts=<PMW crts>" height="730px" width="480px" style="border:none;overflow:hidden;"></iframe>

* locale = en/de (locale of navigation elements, depends on browser locale)
* script_locale = en/de (locale of script elements, depends on language of VP)
* stage = 1..x (where e.g. on which card) in the VP is the learner currently
* userid_ext (a unique anonymized identifier of the learner)
* uid (a uinique identifier of the VP / session currently opened)
* ts (timestamp to avoid any caching issues)
