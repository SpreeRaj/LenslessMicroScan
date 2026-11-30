# LenslessMicroScan

Image reconstruction software for a low-cost **lensless (in-line holographic) microscope**, built as my MSc Computer Science research project at Maynooth University (2018–2019).

In a lensless microscope, a slide of cells sits directly on a bare monochrome image sensor and is lit by a light source. There is no lens, so the sensor records the cells' **diffraction pattern** (an in-line hologram) instead of a focused image. Software then has to turn that pattern back into a clear image of the cells. This repository contains that reconstruction software.

## How the reconstruction works

1. **Propagation (angular spectrum method).** The recorded hologram is transformed into the frequency domain with an FFT. It is multiplied by the free-space transfer function (a "chirp") for the sample-to-sensor distance and light wavelength, then transformed back. This refocuses the light at the plane of the cells.
2. **Twin-image mask.** In-line holograms produce an out-of-focus "twin image" that blurs the result. The cells are located by finding local maxima in the reconstructed amplitude. A circular convolution kernel then grows those points into a mask that covers the cells.
3. **Iterative phase retrieval.** The image is propagated back and forth between the sensor plane and the sample plane. On each pass, values inside the mask are kept, and values outside it are replaced with the scaled background from a reference image taken without a sample. This suppresses the twin image over several iterations.

The inputs are the hologram, a reference (background) image, the sensor pixel size (dx, dy), the propagation distance, the wavelength, the maxima-finding tolerance, the mask radius and the number of iterations.

## Repository layout

| Folder | What it is |
|---|---|
| `FYP-master/` | ImageJ 1.x plugin project (Maven, Java 8). Started from the ImageJ example plugin template and the HoloJ holography plugin, with refactored UI code. |
| `FYP-master/Matlab Files/` | MATLAB prototypes of the angular spectrum method and iterative phase retrieval, used as the reference for the Java version. |
| `LenslessMicroscopeWebApp/` | Spring Boot 2.1 web application (Java 8) that runs the reconstruction pipeline behind a REST API, with a browser UI for uploading images and setting parameters. Includes UML class and sequence diagrams in `src/main/resources/uml diagrams/`. |

## Running the web application

Requirements: Java 8 and Maven (or the included Maven wrapper).

```bash
cd LenslessMicroscopeWebApp/LenslessMicroscopeWebApp
./mvnw spring-boot:run
```

Then open http://localhost:8080.

| Endpoint | Purpose |
|---|---|
| `POST /api/file/upload` | Upload the hologram (`uploadfile`) and reference image (`uploadfile2`), up to 10 MB each |
| `POST /api/reconstruct` | Run the reconstruction. The JSON body has `dx`, `dy`, `distance`, `wavelength`, `tolerance`, `radius`, `iterations`, `amplitude`, `phase` and `butterworth` |
| `GET /api/file/all`, `GET /api/file/{filename}` | List and download stored files |

## Running the ImageJ plugin

1. Import `FYP-master` into your IDE as a Maven project, using JDK 8.
2. Set `com.mycompany.imagej.Reconstruct` as the main class and run it. This starts ImageJ with the HoloJ plugin loaded.

## Known limitations

This is research prototype code from 2019 and has not been maintained since.

- The web app opens the reconstructed image in ImageJ windows on the machine running the server, so it needs a desktop session and doesn't return the image over the API.
- `LenslessMicroscopeApplication` still contains hard-coded test paths and debug output.
- IDE and build files (`.idea/`, `.gradle/`, `.settings/`) are committed and could be removed.

## Credits

- The MATLAB angular spectrum implementation was written by Dr Bryan Hennelly, Maynooth University.
- Builds on **HoloJ** by Luca Ortolani and Pier Francesco Fazzini, the **ImageJ** example plugin template, and the 3D plotting classes by Kai Uwe Barthel. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licence

My original code is released under the MIT licence (see [LICENSE](LICENSE)). Third-party code keeps its own licence. In particular, HoloJ and code adapted from it may be used only for educational, research and not-for-profit purposes.
