Setting Up STARFISH On Local Device
(mainly written for Windows)

1. Create folder named 'STARFISH'.
2. Download Starfish files to 'STARFISH' folder: [link here](https://www.particleincell.com/files/starfish/jar/starfish.jar1).
2. Download Java (at least Java 16 and newer): [link here](https://www.oracle.com/java/technologies/downloads/#jdk17-windows).
3. Download Starfish simulation files to 'STARFISH' folder from: [link here](https://github.com/uscaspen/simulations).
&nbsp;&nbsp;&nbsp;&nbsp;a. boundaries.xml
&nbsp;&nbsp;&nbsp;&nbsp;b. domain.xml
&nbsp;&nbsp;&nbsp;&nbsp;c. interactions.xml
&nbsp;&nbsp;&nbsp;&nbsp;d. materials.xml
&nbsp;&nbsp;&nbsp;&nbsp;e. starfish.xml
&nbsp;&nbsp;&nbsp;&nbsp;f. StarfishCLI.jar
4. Download Paraview: [link here](https://www.paraview.org/download/).
5. Open up command prompt (Windows key + R, type in `cmd` then press enter) and navigate to the 'STARFISH' folder you created in Step 1. (On the lab computer, type this line into command prompt: `cd desktop/STARFISH`.)
6. Type this line into command prompt and press enter: `java -jar StarfishCLI.jar`. This begins the simulation.
7. To view results, open and display in the Paraview app.
