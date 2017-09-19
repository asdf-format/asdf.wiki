* Based on feedback at the Astropy Coordination Meeting there seems to be broad support for this
* Tags and schemas should be moved to `astropy/io/asdf`
  * It's not clear yet whether all relevant schemas should be moved or whether the generic ones should remain in `asdf-standard`
* It will be necessary to add an astropy-specific ASDF extension
  * This will break existing code that expects certain ASDF schemas to come from ASDF itself (e.g. JWST pipeline)
* This will be targeted for the 2.0 release of asdf and possibly the 3.1 release of astropy
* Open a PR in astropy and add Tom A. as a reviewer
* Eventually we want to determine whether the existing machinery in astropy that is used to serialize to YAML and ECSV can be used in the implementation of ASDF tag classes, thus reducing code duplication
  * Try to see whether tests in `astropy/io/misc/tests/test_yaml.py` can be generalized so that they can be used for testing ASDF as well