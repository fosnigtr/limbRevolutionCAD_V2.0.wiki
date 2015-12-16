### limbRevolution.CAD resolution
limbRevolution.CAD's modification resolution is limited by the method used to generate the model's file (i.e., scanner). See your scanner's manual or contact the manufacture for details. 
### The Home tab
The home tab is your portal for opening, importing, saving, and exporting model files. This tab also gives you access to limbRevolution.CAD's manual and souce code.
### Opening files
Open saved model files with the file extension .mat. The .mat file is limbRevolution.CAD's default file format and should be used during the model modification process. It is good practice to include the patient's last and first name and the modification date in the model's filename.  
### Importing .aop files
The American Academy of Orthotics and Prosthetists file format standard or .aop is the industry standard for for prosthetic computer aided manufacturing (CAD). Import .aop files into limbRevolution by clicking the "Import" button on the "Home" tab and select the .aop file you would like to import. For more information the .aop file format standard see ???.
### Importing .stl files
Currently, limbRevolution.CAD does not support .stl file importing or modification. Look for this tool in future limbRevolution.CAD releases.
### Saving files
Save you model and modifications as .mat files through out the model modification process with the "save as" and "save" buttons located in the "Home" tab and top right of limbRevolution.CAD's window.
### Exporting .tap files
Create printing projects by exporting models as .tap file. The .tap file format is widely used in the CNC industry. Tool path instructions contained in the .tap file are communicated to Prosthetic Design, Inc.'s additive manufacturing machine by Mach 3, a PC-based machine control software.
### Exporting .stl files
Currently, limbRevolution.CAD does not support .stl file exporting. Look for this tool in future limbRevolution.CAD releases.
### Help documentation
For all questions pertaining to operating limbRevolution.CAD refer to this manual. Access this manual using the "Help" button located on limbRevolution.CAD's "Home" tab. For any other question email our support team at fosnight@prostheticdesign.com.
### View source code at GitHub
limbRevolution.CAD's source code is saved, viewable, dowloadedable for free at GitHub's on line software repository at https://github.com/fosnigtr\newline/limbRevolutionCAD.
### The Socket tools tab
_Overview_:
limbRevolution.CAD supports model angular alignment, extension, circumferential adjustment, and adding trimelines and cylindrical adapters.
### A-P, M-L and height indicator
This tool displays the models diameter in millimeters in the anterior-posterior (A-P) and medial-lateral (M-L) plane in addition to the models height at the mouse location. The indicator read-out is located at the bottom left-hand corner of the canvas. 
### Angular alignment
limbRevolution.CAD allows ?? manual angular alignment resolution of the model in the M-L (medial-lateral) and A-P (anterior-posterior) planes. The Align tool will appear next to the canvas when the "Align" tool is toggled on. Use the scroll bars to align the model in the A-P and M-P planes and select "OK" after updating the alignment. Select "Cancel" to undo all alignment adjustments made during the modification and to exit the alignment tool.
### Extending model
limbRevolution.CAD allows extension of the model along the model's long axis. The extend resolution is limited by the resolution of the device used to generate the model (i.e., your scanner resolution). The Extend tool will appear next to the canvas when the tool is toggled on. Select "Cancel" to undo extension made during the modification and to exit the extension tool. Click the "select top of section" and "select bottom of section" buttons and choose the top and bottom of the section to extend by double clicking on the model. A orange ring delineates the section. Then enter the value to extend the section in millimeters in the "extend by" text box and press enter to apply the modification. Select "OK" to accept the modification or "Cancel" to undo the extension. The extension tool applies the modification by stretching the model long its long axis.
### Adjust model's circumference
THIS TOOLS IS NOT IMPLEMENTED IN V 2.0. 
### Add trim lines
limbRevolution.CAD allows addition of trim lines to the model. The trim lines tool will appear next to the canvas when the tool is toggled on. Draw trim lines on the model by clicking the model. Input the circumferential adjust value in millimeters and press enter to apply the adjust above the trim lines. Select "Cancel" to undo trim lines added during the modification and to exit the trim lines tool. 
### Add cylindrical adapter
limbRevoltuion.CAD allows addition of cylindrical adapters (i.e., lock void) to the model componentry attachment (i.e., pylon and pyramids). The adapter tool will appear next to the canvas when the tool is toggled on. In the extend by text box input the distance (in millimeters) to extend the adapter from the very distal end of the model. Press enter to apply the adapter. Change the diameter of the adapter by inputing a value in millimeters in the adapter diameter text box. Align the adapter in the anterior-posterior (A-P) and medial-laterial (M-L) planes using the scroll bars. Press "OK" to except the modifications. Select "Cancel" to remove the adapter and ext the adapter tool.  
### The Templates tab
The Templates tab is your portal for automated and semi-automated model modification. 
### Revolution liner
The Revolution liner tool semi-automates building inner and outer molds for manufacturing Revolution liners. Toggle on the tool to build inner and outer Revolution liner molds. The tool will first prompt you to manually align the model (Section \ref{AngAlign}) then to apply the cylindrical adapter (Section \ref{Adapt}). You will then be prompted to save the outer mold as a .mat file. The tool will then build the inner mold and prompt you to save the inner mold as a .mat file. Assure the inner and outer molds were built properly by assembling them using the asseble tool (Section \ref{Assem}). Prepare inner and outer mold print projects using the export .tap or .stl tool located on the Home tab (Sections \ref{ExportTAP} and \ref{ExportSTL})
### The Assembly tools tab
_Overview_:The Assembly tools tab allow part (e.g., inner and outer Revolution Liners molds) assembly. Use this tool to check that you parts will assemble as desired. 
### Assemble
Assemble two parts (e.g., inner and outer Revolution Liners molds) for inspection. When the tool is toggled on you will be prompted to select the inner mold .mat file and then the outer .mat file. The parts are assembled and displayed on the canvas for inspection.
### The "Print project" tab
NOT IMPLEMENTED IN V2.0.
### Help documentation
NO IMPLEMENTED IN V2.0

	
