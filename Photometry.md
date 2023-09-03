The application does currently support two different photometry formats - OGLE's .dat files (currently being close to universal industry standard) as well as custom .phot format developed specifically for this application.

.dat files are essentially csv-like files, containing 3 columns delimited by whitespaces, with the first column containing measurement time with 5 decimal places accuracy, and both measured magnitude and predicted measurements' standard deviation with 3 decimal places accuracy.

.phot file does concentrate photometric data for multiple stars (usually at least a few hundred of them) in binary form, storing time as double precision float and magnitude with its uncertainty as single precision floats. Each file contains a hashmap containing metadata required to access photometry for each star separately without iterating over a whole array. Despite that, the files do need to be fully loaded into RAM to become accessible.


The tables below represent both file types' properties as well as some simple benchmarks showing practical differences between them. Content contained in them should contain enough data to decide which one is right for the specific application.

| Format                 | .phot       | .dat          |
| :---                   |    :----:   |    :---:      |
| Type                   | Binary      | Text-based    |
| Human-readable         | No          | Yes           |
| Memory-mapped          | Yes         | No            |
| Appendable*            | No          | Yes           |
| Segmented**            | No          | Yes           |
| Size of measurement    | 16B         | 24B           |
| Memory access pattern  | Sequential  | Random        |