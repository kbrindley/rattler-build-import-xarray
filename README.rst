.. code-block::

   > conda create --name rattler-build-0.66 --channel conda-forge "rattler-build=0.66" --yes
   > conda activate rattler-build-0.66
   (rattler-build-0.66) > rattler-build build --recipe recipe --channel conda-forge --env-isolation strict
   ...
    │ ╭─ Running build script
    │ │ %SRC_DIR%>IF "" == "" (
    │ │
    │ │  call "%SRC_DIR%\build_env.bat"
    │ │ )
    │ │ %SRC_DIR%>python -c "import xarray"
    │ │ Traceback (most recent call last):
    │ │   File "<string>", line 1, in <module>
    │ │     import xarray
    │ │   File "%PREFIX%\Lib\site-packages\xarray\__init__.py", line 3, in <module>
    │ │     from xarray import coders, groupers, indexes, testing, tutorial, ufuncs
    │ │   File "%PREFIX%\Lib\site-packages\xarray\groupers.py", line 34, in <module>
    │ │     from xarray.core.dataarray import DataArray
    │ │   File "%PREFIX%\Lib\site-packages\xarray\core\dataarray.py", line 39, in <module>
    │ │     from xarray.core.dataset import Dataset
    │ │   File "%PREFIX%\Lib\site-packages\xarray\core\dataset.py", line 4, in <module>
    │ │     import asyncio
    │ │   File "%PREFIX%\Lib\asyncio\__init__.py", line 45, in <module>
    │ │     from .windows_events import *
    │ │   File "%PREFIX%\Lib\asyncio\windows_events.py", line 8, in <module>
    │ │     import _overlapped
    │ │ OSError: [WinError 10106] The requested service provider could not be loaded or initial
    │ │ ized
    ...
    │ │
    │ ╰─────────────────── (took 3 seconds)
    │
    ╰─────────────────── (took 8 seconds)
   Error:   × Script failed to execute
