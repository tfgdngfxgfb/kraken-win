Windows 11
==========

This fork targets standard 64-bit CPython 3.14 and 3.15 with official PyTorch
2.15.0 and TorchVision 0.29.2 wheels. The current local Windows build was
verified with CPython 3.15.2.
Use a virtual environment. Run these commands in PowerShell from this fork's
checkout. Enable UTF-8 mode in every new terminal: HTRMoPo 0.6 reads its Unicode
metadata using the interpreter's default encoding.

.. code-block:: powershell

   $env:PYTHONUTF8 = '1'
   py -3.15 -m venv .venv315
   .\.venv315\Scripts\python.exe -m pip install --upgrade pip
   .\.venv315\Scripts\python.exe -m pip install 'torch==2.15.0' 'torchvision==0.29.2' --index-url https://download.pytorch.org/whl/cpu

For Python 3.14, replace ``-3.15`` with ``-3.14`` and use a separate environment.

CPU and NVIDIA CUDA
-------------------

The 2026-10-28 update uses unmodified official PyTorch 2.15.0 and TorchVision
0.29.2 Windows wheels. PyTorch binding compilation and private PyLaia binding
payloads are no longer used. A Python exit callback calls the official
``torch._C._cudnn_clear_dropout_state`` function before DLL unload: CUDA LSTM
dropout otherwise still crashes at process exit on Windows Python 3.15.
The official binding files remain unmodified.
CPU inference is available with ``-d cpu``.

For an NVIDIA GPU, install both official CUDA 13.2 packages in place of the CPU
packages before installing Kraken:

.. code-block:: powershell

   .\.venv315\Scripts\python.exe -m pip install --upgrade 'torch==2.15.0' 'torchvision==0.29.2' --index-url https://download.pytorch.org/whl/cu132
   .\.venv315\Scripts\python.exe -c "import torch; print(torch.__version__); print(torch.cuda.is_available()); print(torch.cuda.get_device_name(0))"

CUDA 13.2 needs a compatible NVIDIA driver. The separate CUDA toolkit is not
required to use the official wheels. CUDA, cuDNN and dropout remain enabled.
Use matching CPU or CUDA variants of both packages. The runtime checks require
PyTorch 2.15 or newer on Windows Python 3.15 and reject the old 2.14.1 runtime
before models are loaded.

Python 3.15 native dependencies
-------------------------------

The local Windows bundle supplies the scikit-image 0.26.0 and Core ML parser
wheels. PyYAML 6.0.4 has an official Windows x64 wheel for CPython 3.15 on
PyPI. When installing from the source checkout with a local wheel directory,
pass that directory to pip with ``--find-links``.

For a source build of scikit-image, install Visual Studio Build Tools with the
C++ workload, Windows SDK, and bundled LLVM/Clang tools. Clang is needed for its Pythran
C++ code; ``include-v2=false`` matches upstream's wheel layout. No scikit-image
source modifications are required.

.. code-block:: powershell

   $taskVswhere = Join-Path ([Environment]::GetEnvironmentVariable('ProgramFiles(x86)')) 'Microsoft Visual Studio\Installer\vswhere.exe'
   $taskVsRoot = & $taskVswhere -latest -products '*' -requires Microsoft.VisualStudio.Component.VC.Llvm.Clang -property installationPath
   if (-not $taskVsRoot) { throw 'Visual Studio LLVM tools were not found.' }
   $taskClangBin = Join-Path $taskVsRoot 'VC\Tools\Llvm\x64\bin'
   $env:PATH = "$taskClangBin;" + $env:PATH
   $previousCC = $env:CC
   $previousCXX = $env:CXX
   try {
       $env:CC = 'clang-cl'
       $env:CXX = 'clang-cl'
       .\.venv315\Scripts\python.exe -m pip install 'scikit-image>=0.26.0,<0.27' --config-settings 'setup-args=--vsenv' --config-settings 'setup-args=-Dinclude-v2=false'
       if ($LASTEXITCODE -ne 0) { throw 'scikit-image build failed' }
   } finally {
       $env:CC = $previousCC
       $env:CXX = $previousCXX
   }
   .\.venv315\Scripts\python.exe -m pip install -c maintenance/dependency-constraints.txt -e '.[test,pdf]'
   .\.venv315\Scripts\python.exe -m pip check
   .\.venv315\Scripts\kraken.exe --help
   .\.venv315\Scripts\ketos.exe --help

Kraken 7.3 integration
----------------------

Kraken 7.3 adds model-specific inference options, separate Arrow training
shards based on XML splits, and fixes for PP-OCRv6, line geometry and reading
order. This fork also keeps the forced-alignment calculation on the same
device as its input. The bundled segmentation model is the same file as in
the validated 7.1.1-fork6 build.

For training, replace the removed ``--resize add`` and ``--resize both``
values with ``union`` and ``new``. The legacy polygon extraction settings are
accepted for compatibility and are ignored. Recompile old Arrow datasets to
use the current extractor consistently for training and inference.

Dependency versions
-------------------

The 2026-12-06 update includes lxml 6.2.1 for XML parsing, NumPy 2.5.5,
FileLock 4.3.3 and PyYAML 6.0.4. Documentation uses Sphinx 9.2.0, MyST
5.2.0 and Docutils 0.23.1. Exact versions are recorded in
``maintenance/dependency-constraints.txt``.

The upstream SymPy 1.15.0rc3 release candidate pairs with mpmath 1.4.1,
as specified by PyLaia 1.2.14. Optional W&B 0.31.3 uses cwevals 0.0.1b3
and OpenTelemetry 1.46.1 with its matching 0.67b1 components.

Use ``-c maintenance/dependency-constraints.txt`` to reproduce these versions,
along with ``--find-links`` folders for any locally supplied wheels.
Existing transfer ZIPs retain their recorded dependency sets and are not
changed by updating this source checkout. In particular, fork4 and earlier
ZIP installers still target the historical PyTorch 2.14.1 runtime.

PyLaia compatibility
--------------------

Kraken does not depend on the PyLaia Python package. The supplied PyLaia
``1.2.14+fork.20261206`` bundle uses the same official PyTorch 2.15.0 and
TorchVision 0.29.2 CPU/CUDA 13.2 wheels. PyLaia 1.2.14 requires Python 3.15
and can share Kraken's Python 3.15 environment. The earlier 1.2.8 bundle still requires the older PyTorch runtime.

Extract the complete 1.2.14 ZIP and install its wheel into the Kraken environment
after the official CPU or CUDA runtime has been installed above. Replace the
bundle directory below with its actual location:

.. code-block:: powershell

   $pylaiaBundle = 'C:\path\PyLaia-1.2.14-fork.20261206-Windows-x64'
   .\.venv315\Scripts\python.exe -m pip install --find-links "$pylaiaBundle\wheels\cp315" --find-links "$pylaiaBundle\compatibility" -c maintenance/dependency-constraints.txt "$pylaiaBundle\wheels\pylaia-1.2.14+fork.20261206-py3-none-any.whl[language-model]"
   .\.venv315\Scripts\python.exe -m pip check

The language-model extra installs the supplied Flashlight/KenLM native wheels.
For optional W&B support, use ``[language-model,wandb]`` instead. Its W&B
and cwevals wheels are in the bundle's compatibility directory. PyLaia and
Kraken both retain Python cleanup of cuDNN dropout state before shutdown;
the official Torch binding files are not modified.

The local integration checks cover both import orders, three CTC training
steps with finite gradients and updated weights, checkpoint round-trips,
Kraken OCR and segmentation, native language-model decoding and offline W&B.
The local transfer package includes its own validation record.

The optional ``maintenance/windows315/verify_shared_pylaia.py`` helper can be
used to repeat the training checks. Run both import orders as separate
processes; omit ``--require-cuda`` on CPU:

.. code-block:: powershell

   .\.venv315\Scripts\python.exe -I maintenance/windows315/verify_shared_pylaia.py --import-order kraken-first --require-cuda
   .\.venv315\Scripts\python.exe -I maintenance/windows315/verify_shared_pylaia.py --import-order laia-first --require-cuda

The binding builder and assembler in that directory are historical tools for
reproducing old builds; they are not part of the new installation path.

Model formats and PDFs
----------------------

Both legacy ``.mlmodel`` and ``.safetensors`` models use PyTorch for inference.
Core ML's macOS-only native prediction runtime is not required. Its warnings
about missing native runtime extensions on Windows do not prevent loading
Kraken models. The standard line segmentation model is unchanged.

Install this fork's PDF extra to include PDFium and its prebuilt Windows library:

.. code-block:: powershell

   .\.venv315\Scripts\python.exe -m pip install -c maintenance/dependency-constraints.txt -e '.[pdf]'

PDF pages are rendered at 300 dpi. No separate libvips installation is required.
Image input works without this optional dependency.

Local tests
-----------

.. code-block:: powershell

   $env:PYTHONUTF8 = '1'
   $env:OMP_NUM_THREADS = '1'
   $env:MKL_NUM_THREADS = '1'
   .\.venv315\Scripts\python.exe -m pytest -m 'not network and not slow'

The runtime regression checks exercise Python autograd callbacks and normal
process exit both with a direct call to the official cleanup API and after
importing Kraken, which registers that cleanup automatically. CUDA checks
also cover cuDNN LSTM dropout and backward propagation. GPU tests run when a
CUDA-enabled PyTorch installation and a GPU are available. Distributed
execution, ``torch.compile`` and free-threaded Python are outside this validation.

Use ``--workers 0`` when training from notebooks or scripts without a guarded
entry point. Command-line training supports worker processes. In Python
scripts using workers, place execution inside ``if __name__ == '__main__':``
so Windows can spawn workers safely.

The Windows and Linux test-and-build workflow is configured for manual runs.
It installs the official CPU PyTorch and TorchVision wheels.
