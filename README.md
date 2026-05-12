# FNN Plot .bin files - Visualization and Analysis Tool


## 📋 General Information
The **plot-bin.exe** is a Graphical User Interface (GUI) application developed in Python for visualization, analysis, and processing of binary files (`*.bin`) from the lightning monitoring stations of the FNN network. The application allows viewing, filtering, deconvolving, and exporting high-frequency (HF) and low-frequency (LF) signal data.


## 🎯 Main Features
### 1. **File Reading**
- Loads and extracts information from FNN binary files
- Supports diffrent B2D transformers can be selected: `B2D embebed` or `B2D local` (mainly for debug and tests pre production)
- Identifies the station if the JSON database is avaliable (`.\FNN_network.json`, in the same relative path as the `plot-bin.exe` or on a `specific predetermined path`)

### 1.a. **High-Frequency (HF) Signal Processing**
#### Features:
- ✅ HF original signal visualization
- ✅ Zero-Order Hold (ZOH) deconvolution for antenna response correction
- ✅ Automatic hardware offset removal
- ✅ Conversion to physical units (V/m)
- ✅ Interactive peak/point selection

#### HF Controls:
- `Show RAW HF`            - View raw signal
- `Show DECONVOLVED HF`    - View deconvolved signal
- `Remove Offset from BIN` - Remove the offset (the hardware-defined priority)
- `Convert units to V/m`   - Enable calibration (convert from units to V/m)
- Fine-tuning offset       - Adjust offset manually with Set/Reset

### 1.b. **Low-Frequency (LF) Signal Processing**
#### Features:
- ✅ Automatic decimation for efficient viewing
- ✅ Noise filtering at 60Hz and harmonics using **least-squares frequency estimation [NEW]**
- ✅ ZOH deconvolution in multiple types of signal
- ✅ Optional vector normalization (0-1)
- ✅ Interval selection (2 points) for change analysis for identification of Continuing Currents (CC)

#### LF Controls:
- `Show RAW LF`                   - View raw signa (only exists in old versions)
- `Show DECIMATED LF`             - View decimated signal
- `Show FILTERED LF`              - View the signal filtered of the 60Hz-noise component 
- `Show DECONVOLVED DECIMATED LF` - View deconvolution of the decimated signal
- `Show DECONVOLVED FILTERED LF`  - View deconvolution of the filtered signal
- `Normalize BEFORE deconv`       - Normalize all the signals before deconvolution
- `Remove Offset from BIN`        - Remove the offset (the hardware-defined priority)
- `Convert units to V/m`          - Enable calibration (convert from units to V/m)

#### Continuing Currents Analysis:
When 2 points are selected on the LF signal, the system automatically calculates:
- **Initial and final values**: Time and amplitude values of the points that comprise the selected interval
- **Duration** (ms):            Variation of time
- **Δ Amplitude**:              Variation of amplitude

### 2. **Graph Interactivity**
- **Click on points**:         Select/deselect points on the plot
- **HF mode**:                 Unlimited peak selection
- **LF mode**:                 Up to 2 points to define the analysis interval
- **Real-time visualization**: Red span highlights the selected LF interval
- **Zoom and Pan**:            Navigation tools integrated via matplotlib toolbar

### 🎨 Plot Colors
#### HF Signals:
- 🔵 **Blue**           - Original (raw) signal
- 🔴 **Red**            - Deconvolved signal
- 🟠 **Orange**         - Marked peaks
- ⬛ **Black (dashed)** - Offset line

#### LF Signals:
- 🔵 **Blue**           - Original (raw) signal (if available)
- 🟡 **Yellow**         - Decimated
- 🟢 **Green**          - 60Hz filtered
- 🟣 **Purple**         - Decimated deconvolved
- 🟠 **Orange**         - 60Hz filtered deconvolved
- 🔴 **Red span**       - Selected interval (LCC)
- ⬛ **Black (dashed)** - Offset line

### Export Full Data:
- **Export CSV**: Exports the full time series with multiple signal versions
- **HF**: Original signal, offset-removed, deconvolved
- **LF**: All processed versions according to selection

### Output Formats:
```
Complete HF vector:     [timestamp]_pointsHF.csv
Complete LF vector:     [timestamp]_pointsLF.csv
Results of HF peaks:    [timestamp]_peakresult.csv
Result of LF intervall: [CODE_sta]_[filter]_[timestamp]_LCCresult.csv
```


## 📊 GUI Structure

### Left Panel (Left Frame):
- **Action Buttons**:
  - `Update` - Refresh the view
  - `Config` - System settings
  - `Save PEAK/LCC result` - Save analysis
  - `Export CSV` - Export data
  - `Clear` - Clear selected points

- **Processing Checkboxes** (vary by HF/LF)
- **Fine-tuning Offset Field** with Set/Reset
- **Information Panel**:
  - Selected points (HF: peaks, LF: interval)
  - Automatic calculations (duration, amplitude, gradient)

### Center Panel:
- **Matplotlib plot** embedded in Tkinter canvas
- **Navigation Toolbar**: Zoom, pan, home, save, configure subplots
- **Pick Event Listener**: Click detects and marks selected points


## ⚙️ Dependencies
```
customtkinter          # Modern GUI
matplotlib             # Plotting
scipy                  # Signal processing (filters)
numpy                  # Numerical operations
CTkMessagebox          # Message boxes
```


## 🚀 How to Use
### **Related files**:
The `plot-bin.exe` executable, which plots files with the .bin extension. 
The `B2D.py` file, used to convert the .bin file into a readable format. 
The `FNN_network.json` file (optional), which contains the dictionary of station names. 

### **Getting Started**
All the files mentioned above should be placed in the “C:\Users\ `your user` \AppData\Local\FNN” directory.  

### **Associating .bin files with the FNNplot_bin.exe program**
Simply associate the .bin file extension with the `plot-bin.exe` program. Follow the steps below: 
1. Place all the provided files in the root directory of the “C:\Users\ `your user` \AppData\Local\FNN” directory.
2. Make sure there is a .bin file available on your computer. 
3. In the Windows Start menu, search for “Set a default app” and open the corresponding option. 
4. A Settings window will open, on the 
Apps → Default apps tab. 
5. In the search bar on this tab, type “.bin”. 
6. Click the “Choose a Default App” button.  
7. Scroll to the bottom of the list and select “Choose a file from your PC”. 
8. A window similar to File Explorer will open. Navigate to the directory mentioned at 1., select the `plot-bin.exe` file and double-click it. 
9. Back at the scroll bar, scroll to the bottom again and click “Set default.” This ensures that Windows will automatically recognize .bin files in the future. 
10. From now on, to open any .bin file, simply double-click it. 


## 🔄 Processing Flow
```
┌────────────────────────────────┐
│         Load .bin file         │
└────────────────┬───────────────┘
                 │
        ┌────────▼────────┐
        │   Extract B2D   │
        │   Info & Data   │
        └────────┬────────┘
                 │
      ┌──────────▼──────────┐
      │   Identify Station  │
      │   Codes + Factors   │
      └──────────┬──────────┘
                 │
        ┌────────▼────────┐
        │    HF or LF?    │
        └─┬─────────────┬─┘
          │             │
  ┌───────▼───┐     ┌───▼───────┐
  │ HF CHANNEL│     │LF CHANNEL │
  └───┬───────┘     └───────┬───┘
      │                     │
      │          ┌──────────▼────────┐
      │          │     Decimation    │
      │          │ Estimate + Remove │
      │          │ 60Hz and harmonic │
      │          └──────────┬────────┘
      │                     │
    ┌─▼─────────────────────▼─┐
    │    ZOH deconvolution    │
    └─┬─────────────────────┬─┘
      │                     │
      │            ┌────────▼──────┐
      │            │   Normalize   │
      │            └────────┬──────┘
      │                     │
    ┌─▼─────────────────────▼─┐
    │ Visualize + Interact    │
    │ (Click to mark points)  │
    └────────────┬────────────┘
                 │
      ┌──────────▼──────────┐
      │ Process and Export  │
      │      CSV Data       │
      └─────────────────────┘
```


## ⚠️ Error Handling
### Implemented Validations:

1. **Invalid BIN File**
   - Checks if the filename contains 'LF' or 'HF'
   - Validates data extraction with B2D/B2D_peak
   - Validates header and data integrity

2. **Sampling Frequency**
   - Validates calculated Fs (4990-5010 Hz for LF)
   - Forces Fs=5000Hz with a warning if outside the range

3. **Invalid Offset**
   - Detects offset=0 or None
   - Automatically calculates it from the filtered signal
   - Allows manual adjustment with validation

4. **GPS Coordinates**
   - Handles missing station data
   - Sets default values to "NaN" if not found
   - Validates expiration dates

5. **Error Messages**
   - Displays via CTkMessagebox (GUI)
   - Falls back to the console if GUI fails
   - Option to close the application on critical errors


##
**Important Note**: This application is optimized for specific FNN data. Adaptations may be required for other data formats.
