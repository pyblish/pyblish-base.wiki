# Successful publish

```python
--------------------------------------------------------------------------------
pyblish version 1.0.6
--------------------------------------------------------------------------------

User Configuration @ None

Available plugin paths:
    - C:\pythonpath\pyblish_maya\plugins
    - C:\pythonpath\pyblish_napoleon\plugins
    - C:\pythonpath\pyblish\plugins

Available plugins:
    - ExtractAlembic                               demo.alembic
    - ExtractModelAsMa                             demo.model
    - ExtractModelAsMb                             demo.model
    - ExtractModelAsObj                            demo.model
    - NapoleonConformAsset                         napoleon.model, napoleon.rig.animation
    - NapoleonExtractAnimationAsCurves             napoleon.animation.curves
    - NapoleonExtractAnimationAsPointcache         napoleon.animation.pointcache
    - NapoleonExtractAsMb                          napoleon.model, napoleon.rig.animation
    - NapoleonSelectViaObjectSet
    - SelectCurrentDate
    - SelectCurrentFile
    - SelectCurrentUser
    - SelectCurrentWorkingDirectory
    - SelectObjectSet
    - SelectTransform
    - SelectWorkspace
    - ValidateMutedChannels                        demo.animation
    - ValidateNamingConvention                     demo.model

--------------------------------------------------------------------------------
Processing

SelectWorkspace...
SelectCurrentFile...
SelectCurrentWorkingDirectory...
SelectObjectSet...
#     INFO     Adding instance: Napoleon
SelectTransform...
SelectCurrentDate...
SelectCurrentUser...
NapoleonSelectViaObjectSet...
#     INFO     Found: Napoleon
ValidateNamingConvention...
ValidateMutedChannels...
ExtractModelAsObj...
NapoleonExtractAnimationAsPointcache...
NapoleonExtractAsMb...
#     DEBUG    Processing instance: Napoleon
#     INFO     Extracting Napoleon locally..
#     INFO     Moving Napoleon relative working file..
#     INFO     No existing directory found, creating..
#     INFO     Clearing local cache..
#     INFO     Extraction successful.
ExtractModelAsMa...
ExtractAlembic...
ExtractModelAsMb...
NapoleonExtractAnimationAsCurves...
NapoleonConformAsset...
#     DEBUG    Processing instance: Napoleon
#     INFO     Conforming commit directory: C:\Users\marcus\Dropbox\AF\development\marcus\pyblish\pyblish-napoleon\examples\napoleon\assets\Napoleon\model\private\marcus\maya\published\20140925_120822\napoleon.model\Napoleon
#     INFO     Parent asset: C:\Users\marcus\Dropbox\AF\development\marcus\pyblish\pyblish-napoleon\examples\napoleon\assets\Napoleon\model
#     INFO     Conforming to: C:\Users\marcus\Dropbox\AF\development\marcus\pyblish\pyblish-napoleon\examples\napoleon\assets\Napoleon\model\public\v009
#     INFO     Moving from C:\Users\marcus\Dropbox\AF\development\marcus\pyblish\pyblish-napoleon\examples\napoleon\assets\Napoleon\model\private\marcus\maya\published\20140925_120822\napoleon.model\Napoleon to C:\Users\marcus\Dropbox\AF\development\marcus\pyblish\pyblish-napoleon\examples\napoleon\assets\Napoleon\model\public\v009

--------------------------------------------------------------------------------
                                                               Time taken: 0.19s
Summary:
    - "Napoleon" processed by: "NapoleonExtractAsMb", "NapoleonConformAsset"
        Committed to: C:\Users\marcus\Dropbox\AF\development\marcus\pyblish\pyblish-napoleon\examples\napoleon\assets\Napoleon\model\private\marcus\maya\published\20140925_120822\napoleon.model\Napoleon
        Conformed to: C:\Users\marcus\Dropbox\AF\development\marcus\pyblish\pyblish-napoleon\examples\napoleon\assets\Napoleon\model\public\v009

# pyblish.main : Processed 1 instances successfully # 
```

# Validation failure

```python
--------------------------------------------------------------------------------
pyblish version 1.0.6
--------------------------------------------------------------------------------

User Configuration @ None

Available plugin paths:
    - C:\pythonpath\pyblish_maya\plugins
    - C:\pythonpath\pyblish_napoleon\plugins
    - C:\pythonpath\pyblish\plugins

Available plugins:
    - ExtractAlembic                               demo.alembic
    - ExtractModelAsMa                             demo.model
    - ExtractModelAsMb                             demo.model
    - ExtractModelAsObj                            demo.model
    - NapoleonConformAsset                         napoleon.model, napoleon.rig.animation
    - NapoleonExtractAnimationAsCurves             napoleon.animation.curves
    - NapoleonExtractAnimationAsPointcache         napoleon.animation.pointcache
    - NapoleonExtractAsMb                          napoleon.model, napoleon.rig.animation
    - NapoleonSelectViaObjectSet
    - NapoleonValidateSets                         *
    - SelectCurrentDate
    - SelectCurrentFile
    - SelectCurrentUser
    - SelectCurrentWorkingDirectory
    - SelectObjectSet
    - SelectTransform
    - SelectWorkspace
    - ValidateMutedChannels                        demo.animation
    - ValidateNamingConvention                     demo.model

--------------------------------------------------------------------------------
Processing

SelectWorkspace...
SelectCurrentFile...
SelectCurrentWorkingDirectory...
SelectObjectSet...
#     INFO     Adding instance: Napoleon
SelectTransform...
SelectCurrentDate...
SelectCurrentUser...
NapoleonSelectViaObjectSet...
#     INFO     Found: Napoleon
ValidateNamingConvention...
NapoleonValidateSets...
#     DEBUG    Processing instance: Napoleon
There were errors:
#     ERROR    Napoleon: Napoleon did not have required set(s):geometry_SEL
#     WARNING  There were errors
#     WARNING  Cancelled due to error

--------------------------------------------------------------------------------
                                                               Time taken: 0.09s
Summary:
    - "Napoleon" processed by: "NapoleonValidateSets"

These validations failed:
    Napoleon did not have required set(s):geometry_SEL

# Error: pyblish.main : Validation failed # 
```

# Previous Logging

```python
# pyblish.main : Publishing everything.. # 
# pyblish.backend.plugin : Registered paths: ['C:\\Users\\admin\\Documents\\GitHub\\pyblish-maya\\pyblish_maya\\plugins'] # 
# pyblish.backend.plugin : Appending path from config: C:\Users\admin\Documents\GitHub\pyblish\pyblish/plugins # 
# pyblish.backend.plugin : Looking for plugins in: 
C:\Users\admin\Documents\GitHub\pyblish-maya\pyblish_maya\plugins # 
# pyblish.backend.plugin : Looking for plugins in: 
C:\Users\admin\Documents\GitHub\pyblish\pyblish/plugins # 
# select_object_set.SelectObjectSet : Adding instance: publish_turntable_SEL # 
# select_object_set.SelectObjectSet : Adding instance: publish_model_SEL # 
# pyblish.backend.plugin : Registered paths: ['C:\\Users\\admin\\Documents\\GitHub\\pyblish-maya\\pyblish_maya\\plugins'] # 
# pyblish.backend.plugin : Appending path from config: C:\Users\admin\Documents\GitHub\pyblish\pyblish/plugins # 
# pyblish.backend.plugin : Looking for plugins in: 
C:\Users\admin\Documents\GitHub\pyblish-maya\pyblish_maya\plugins # 
# pyblish.backend.plugin : Looking for plugins in: 
C:\Users\admin\Documents\GitHub\pyblish\pyblish/plugins # 
# validate_naming_convention.ValidateNamingConvention : 	- publish_model_SEL # 
# pyblish.backend.plugin : Registered paths: ['C:\\Users\\admin\\Documents\\GitHub\\pyblish-maya\\pyblish_maya\\plugins'] # 
# pyblish.backend.plugin : Appending path from config: C:\Users\admin\Documents\GitHub\pyblish\pyblish/plugins # 
# pyblish.backend.plugin : Looking for plugins in: 
C:\Users\admin\Documents\GitHub\pyblish-maya\pyblish_maya\plugins # 
# pyblish.backend.plugin : Looking for plugins in: 
C:\Users\admin\Documents\GitHub\pyblish\pyblish/plugins # 
# extract_as_obj.ExtractModelAsObj : 	- publish_model_SEL # 
# extract_as_obj.ExtractModelAsObj : Extracting publish_model_SEL locally.. # 
# extract_as_obj.ExtractModelAsObj : Moving publish_model_SEL relative working file.. # 
# extract_as_obj.ExtractModelAsObj : No existing directory found, creating.. # 
# extract_as_obj.ExtractModelAsObj : Clearing local cache.. # 
# extract_as_obj.ExtractModelAsObj : Extraction successful. # 
# extract_as_ma.ExtractModelAsMa : 	- publish_model_SEL # 
# extract_as_ma.ExtractModelAsMa : Extracting publish_model_SEL locally.. # 
# extract_as_ma.ExtractModelAsMa : Moving publish_model_SEL relative working file.. # 
# extract_as_ma.ExtractModelAsMa : Existing directory found, merging.. # 
# extract_as_ma.ExtractModelAsMa : Clearing local cache.. # 
# extract_as_ma.ExtractModelAsMa : Extraction successful. # 
# extract_alembic.ExtractAlembic : 	- publish_model_SEL # 
c:\users\admin\appdata\local\temp\tmponmy9k
# extract_alembic.ExtractAlembic : Extracting publish_model_SEL locally.. # 
# extract_alembic.ExtractAlembic : Moving publish_model_SEL relative working file.. # 
# extract_alembic.ExtractAlembic : Existing directory found, merging.. # 
# extract_alembic.ExtractAlembic : Clearing local cache.. # 
# extract_as_mb.ExtractModelAsMb : 	- publish_model_SEL # 
# extract_as_mb.ExtractModelAsMb : Extracting publish_model_SEL locally.. # 
# extract_as_mb.ExtractModelAsMb : Moving publish_model_SEL relative working file.. # 
# extract_as_mb.ExtractModelAsMb : Existing directory found, merging.. # 
# extract_as_mb.ExtractModelAsMb : Clearing local cache.. # 
# extract_as_mb.ExtractModelAsMb : Extraction successful. # 
# pyblish.backend.plugin : Registered paths: ['C:\\Users\\admin\\Documents\\GitHub\\pyblish-maya\\pyblish_maya\\plugins'] # 
# pyblish.backend.plugin : Appending path from config: C:\Users\admin\Documents\GitHub\pyblish\pyblish/plugins # 
# pyblish.backend.plugin : Looking for plugins in: 
C:\Users\admin\Documents\GitHub\pyblish-maya\pyblish_maya\plugins # 
# pyblish.backend.plugin : Looking for plugins in: 
C:\Users\admin\Documents\GitHub\pyblish\pyblish/plugins # 
# Warning: pyblish.main : Nothing was conformed # 
# pyblish.main : Finished successfully # 
```