Here is the complete end-to-end workflow for running any hls4ml notebook (Parts 1 through 4) on your split setup—WSL2 (venv\_hls4ml + GTX 1050 GPU) for training and HLS project generation, paired with Windows (Vitis HLS 2025.2) for hardware synthesis targeting your Artix-7 (xc7a100tcsg324-1).



## **Phase 1: One-Time Environment \& Dataset Prerequisites (WSL2)**



\- Python Virtual Environment (venv\_hls4ml):

Ensure "quantizers<2.0.0", pydot, tensorflow (with CUDA/GPU), and hls4ml are installed in venv\_hls4ml, along with graphviz (sudo apt install -y graphviz) in Ubuntu.

Select venv\_hls4ml as the Jupyter kernel in VS Code.



\- Dataset Cache (\~/scikit\_learn\_data):

\- Because fetch\_openml('hls4ml\_lhc\_jets\_hlf') pulls from the local .arff.gz cache in \~/scikit\_learn\_data/openml/openml.org/data/v1/download/21854360/, never run rm -rf \~/scikit\_learn\_data or you will trigger a slow re-download.



## **Phase 2: Model Training (WSL2 — GPU)**



\- Open the training notebook (e.g., 1a\_train\_keras.ipynb or the Part 2 QAT notebook)

\- .Run all cells from top to bottom with the venv\_hls4ml kernel:

&#x09;TensorFlow automatically detects /physical\_device:GPU:0 (GTX 1050) and trains the model.

&#x09;Verify the trained weights/model file is saved to ../models/ (e.g., ../models/keras\_model\_part1.h5) and the test split is saved to ../data/jet-tagging/.



## ***Phase 3: HLS Conversion \& C-Simulation Emulation (WSL2)***



Open the synthesis notebook (e.g., 1c\_hls4ml\_synth.ipynb) in WSL and apply these standard adaptations for your Windows Vitis 2025.2 setup:



**Imports Cell (Cell 2):**

\- Comment out the Linux XILINX\_VITIS PATH line so WSL doesn't raise a KeyError:Python# os.environ\['PATH'] = os.environ\['XILINX\_VITIS'] + '/bin:' + os.environ\['PATH']



**Conversion Cell (Cell 4):**

Point output\_dir to a space-free path on /mnt/d/ (avoiding Projet S9) and set part directly to your installed Artix-7 device (xc7a100tcsg324-1):



Pythonhls\_model = hls4ml.converters.convert\_from\_keras\_model(

&#x20;   trained\_model,

&#x20;   hls\_config=config,

&#x20;   backend='Vitis',

&#x20;   output\_dir='/mnt/d/hls4ml\_prjs/<project\_name>',

&#x20;   part='xc7a100tcsg324-1',

)



**Fixed-Point Emulation Cells (Cells 6–7):**

Run hls\_model.compile() and y\_hls = hls\_model.predict(X\_test) in WSL to verify the fixed-point C++ model's accuracy and ROC curves match the floating-point Keras model.



**Project Generation Cell (Cell 8):**

Replace hls\_model.build(...) with:Pythonhls\_model.write()

This writes firmware/, weights/, tb\_data/, and build\_prj.tcl onto D:\\hls4ml\_prjs\\<project\_name>.



## **Phase 4: Vitis 2025.2 Patch \& HLS Synthesis (Windows)**



Switch to a Windows Command Prompt (cmd.exe) configured with Vitis 2025.2 (D:\\2025.2\\Vitis\\settings64.bat):

1. Navigate to the project directory:

DOS

**cd /d D:\\hls4ml\_prjs**



**cd /d D:\\hls4ml\_prjs\\<project\_name>**

2\. Patch build\_prj.tcl for Vitis 2025.2 compatibility:

Replace the deprecated -maximum\_size flag on config\_array\_partition with -complete\_threshold (if part wasn't set in Phase 3, also verify set\_part xc7a100tcsg324-1):

DOS

**powershell -Command "(Get-Content build\_prj.tcl) -replace '-maximum\_size', '-complete\_threshold' | Set-Content build\_prj.tcl"**

3\. Create build\_opt.tcl to enable C/RTL synthesis (synth 1):

DOS

**(**

**echo array set opt {**

**echo     reset      0**

**echo     csim       0**

**echo     synth      1**

**echo     cosim      0**

**echo     validation 0**

**echo     export     0**

**echo     vsynth     0**

**echo     fifo\_opt   0**

**echo }**

**) > build\_opt.tcl**

4.Execute Vitis HLS batch synthesis:

DOS

**vitis-run --mode hls --tcl build\_prj.tcl**

(Wait for \*\*\*\*\* C/RTL SYNTHESIS COMPLETED \*\*\*\*\* and the generation of myproject\_prj\\solution1\\syn\\report\\myproject\_csynth.rpt.)



## **Phase 5: Report Inspection \& Optional Vivado RTL Synthesis**



1. Read the HLS C-Synthesis Report in WSL (Cell 9):

Python

**hls4ml.report.read\_vivado\_report('/mnt/d/hls4ml\_prjs/<project\_name>')**

Inspect Latency (cycles \& us), Initiation Interval (II), and Utilization Estimates (BRAM\_18K, DSP, FF, LUT).



2\. (Optional) Run Post-Vivado RTL Synthesis (vsynth) on Windows:

To replace Vitis HLS's conservative LUT/FF estimates with true post-synthesis Vivado numbers:

DOS

(

**echo array set opt {**

**echo     reset      0**

**echo     csim       0**

**echo     synth      0**

**echo     cosim      0**

**echo     validation 0**

**echo     export     0**

**echo     vsynth     1**

**echo     fifo\_opt   0**

**echo }**

**) > build\_opt.tcl**

vitis-run --mode hls --tcl build\_prj.tcl

Then re-run

**hls4ml.report.read\_vivado\_report('/mnt/d/hls4ml\_prjs/<project\_name>')**

in WSL to view both reports together.

