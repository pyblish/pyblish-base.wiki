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