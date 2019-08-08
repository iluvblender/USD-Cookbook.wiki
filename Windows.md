
# Adding Custom Plugins to ``usdview``

Based on the trick documented at https://github.com/ColinKennedy/USD-Cookbook/tree/master/tricks/usdview_auto_reloader

```bash
@echo off
setlocal
pushd %~dp0

set DEPS=%~dp0..\deps
set LIBP=%~dp0..\lib
set PYP=%~dp0..\lib\python

set EMBREE_DEPS=%DEPS%\embree
set PYTHON_DEPS=%DEPS%\python
set USDVIEW_DEPS=%DEPS%\usdview-deps
set USDVIEW_PYTHON_DEPS=%DEPS%\usdview-deps-python

set PYTHONPATH=%PYP%;%USDVIEW_PYTHON_DEPS%

set PYTHONPATH=%~dp0..\plugins;%PYTHONPATH%
set PXR_PLUGINPATH_NAME=%~dp0..\plugins\auto_reloader;%PXR_PLUGINPATH_NAME%

set PATH=%PYTHON_DEPS%;%LIBP%;%USDVIEW_DEPS%;%EMBREE_DEPS%

@python "%~dp0usdview" %*
```