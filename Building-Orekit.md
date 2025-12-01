## Java
Java Development Kit and Apache Maven are needed to use Orekit. Begin by installing the .exe version of JDK and the .zip
of Apache Maven. Once both installations are complete, make sure to extract Apache Maven and both it and JDK in Program 
Files, see figure 2.1.

<img width="500" height="411" alt="github1 (1)" src="https://github.com/user-attachments/assets/85e30a2b-88e2-40bd-86b7-a83950079810" />
  
  > Java and Apache Maven in Program Files

Open “Edit the System Environment Variables” through the Windows Start menu and click environment variables.

<img width="395" height="449" alt="image" src="https://github.com/user-attachments/assets/3de577bf-88cf-412f-9398-82764a132b77" />

> Windows System Properties

In this window, make sure to add the location of the Java file with “\bin” under Path of System Variables. Then add 
`M2_HOME` and `MAVEN_HOME` to User Variables with the location of Apache Maven in value. Add the Apache Maven location with 
“\bin” into the Path value of User Variables.

## Install Orekit

With a complete Java IDE, the Orekit library can be loaded. 

To able to use the Orekit library, Hipparchus must be downloaded. Hipparchus is a mathematical library that Orekit _needs_ for propagating orbits, gravity field modeling and more. Go to the [downloads page](https://www.hipparchus.org/downloads.html) and download the `.zip` file listed. Within this files are numerous `.jar` files, all of which will be used. 


To begin Orekit, download the latest .jar file through the `Get the binaries` button on [this page](https://www.orekit.org/download.html). On the same page, download the `.zip` file containing all of Orekit's data. 
Create a folder on your local disk contain both the Hipparchus file unzipped and the new orekit files. 

<img width="600" height="260" alt="519941547-3ccbac98-bd7b-4461-9e74-2639a65a9a56 (1)" src="https://github.com/user-attachments/assets/591bfb7c-6b59-4b7e-899c-19477bebd153" />

> Orekit and Hipparchus in folder. (Note: the other files found in the image are not necessary)

## Build Orekit
With whatever IDE you choose (Eclipse is used here), open a new project. Import all of the new .jar files by creating a new build path. Follow the steps below.

### Import external libraries
Right-click on the project and click on `Add External Archive`

<img width="600" height="668" alt="Screenshot 2025-11-27 214911 (1)" src="https://github.com/user-attachments/assets/3c9c60fd-ce3b-4037-b300-dbf9115af585" />

> Add External Archive



## Understanding Orekit Groups

| Group  | Purpose | 
|---|---|
| `data` | Load Earth models & constants | 
| `time` | Manage dates and time scales | 
| `frames` | Coordinate systems (GCRF, ITRF) | 
| `orbits` | Orbit definitions | 
| `propagation` | Compute motion over time | 
| `gravity/forces` | Physical forces (gravity, drag, thrust) | 
| `events` | Eclipse, horizon crossing, etc | 
| `Vector3D` | Math for positions/velocities | 
| `File` | Load orekit-data folder | 