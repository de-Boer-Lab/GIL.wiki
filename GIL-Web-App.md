# Working with GIL in your browser
## How it works
GIL was initially developed as a command line tool implemented in python. During it's development we realized that it would be extremely useful for many biologists who are not familiar with working on the command line or installing python packages. In order to make GIL as accessible as possible we decided to develop a web application using [Streamlit](https://streamlit.io/). 

The app is freely accessible at **[dbl-gil.streamlit.app](dbl-gil.streamlit.app)** 

## Running GIL 
We feel the format of the web implmentation is rather self-explanatory. Simply put, the user enters the specifications for the indexes they wish generated and then downloads the output. The user is prompted to enter their parameters, which correspond to the arguments for the generate_indexes command in GIL's command line implementation. They are as follows

- Length: The length of the indexes in base pairs. For the streamlit implementation we have restricted length to be between 4 (below 4 there are very few indexes possible) and 16 (above which the use of resources can be unmanagable). If you wish to generate indexes longer than 16 bp you should look into running GIL from the command line. 
- Pool Size (for indexes with length >9): The number of random indexes which will be sampled in order to produce final set. For indexes with length less than 10 this is all possible indexes of that length. This is a key selection for longer indexes, as smaller pools may mean that no/very few indexes will be found in the pool with your specifications. Larger pools will take longer to run, and so the maximum pool size has been constrained to be <90 000 sequences to conserve resources.
- Minimum GC content: The minimum percentage of the bases which can be either G or C.
- Maximum GC content: The maximum percentage of the bases which can be either G or C.
- Minimum Levenshtein distance: The minimum dissimilarity between sequences as calculated by [Levenshtein distance](would be good to link to part of wiki which explains this)
- Maximum Homopolymer Repeats: The maximum number of times the same base can occur **consecutively** in a row within a single index.
- Maximum Dinucleotide Repeats: The maximum number of times a dinucleotide (AA,CC,GG,TT) can occur within a single index.
- Filter Self-Priming (yes/no): If selected GIL will filter generated primers (including indexes) for self-priming interactions. It is **highly** recommended that this remained checked (as it is by default)
- Allow Starting G (yes/no): G's are "blanks" on many sequencers for this reason it can be inadvisable to allow indexes to begin with a G (no signal for first base) depending on the modality. 
- Library Type: The web implmentation allows users to use Illumina TruSeq and NextEra primer sequences for ordering. If you would like to use other primer sequences you should look into running GIL from the command line, where you can provide any arbitrary primer sequences.
- Disallowed Indexes: This allows you to exclude any arbitrary indexes (presuming they are the same length as those being generated) from the final set of indexes GIL will generate for you. This file **must be formatted correctly**; as a plain .txt file containing your disallowed indexes (ACGT only) each on a seperate line.
- Company: GIL is capable of auto-formating your order sheet for ordering from IDT, Thermo or Sigma. Other companies will have distinct formatting guidelines which you must manually modify your order sheet to meet.
- Phosphorothioate modifications (yes/no): This adds an character to your order sheet which will indicate to the company selected that they should modify the final nucleotide of your primers in order to prevent 3' to 5' exonuclease acitvity, ensuring high accuracy.
- Downloads: You can select which files you wish to download. By default your download will include (for each set of 96 indexes):
  - An Index Plate file: Tabular format (8x12) which lists each group of 96 indexes in color balanced formation
  - A Primer Plate file: Tabular format (8x12) which lists each group of 96 indexes, and their flanking primer sequences, in color balanced formation
  - An Order Sheet: An order ready file formatted according to your company selection (see above)
  - A Sample Sheet: A file listing each pair of indexes for your indexed library experiment, according to UDI (by default) or CDI (optionally, see below) strategy. This file is used to demultiplex indexes after sequences. 

After selecting your parameters, you can click on submit in order to submit your request to GIL. Processing usually takes less than a minute. 

After processing is complete a download button will appear, clicking on the button will prompt you to select a place on your computer to save the files. The files are packaged into a .zip archive which you can extract using Windows file explorer or a variety of archive management softwares like 7zip. 

It is possible that your chosen parameters are for some reason incompatible with GIL. The most common offenders are:
- High minimum Levenshtein distance (relative to length)
- Small pool size (coupled with other restrictive parameters)
- A misformatted file uploaded (for the disallowed primers section)

If you receive an error you do not understand or are unable to resolve please let us know at our issues page. 

## Generating CDI Sample Sheets
For more information please see our section on CDI vs UDI strategy.

The web implementation of GIL's Combinatorial Sample Sheet generation works through the user uploading index plate files which contain the rows of indexes they wish to use for generating their CDI-formatted Sample Sheet. Plate files **must** follow the GIL format, with each index in a row being seperated by a tab character and each row of exactly 12 indexes being on a new line. 

Users can select which row they wish to use for each plate uploaded. Row letters are according to standard 96 well plate formatting, with A representing the first row, B representing the second row, and so on. 

Once again, users simply press "Generate Sample Sheet" in order to submit their request to GIL. The most common errors encountered in the CDI module are:
- Index plate files which do not contain 96 indexes
- Index plate files which contain unusual bases (ex. N)
- Index plate files which are otherwise improperly formatted (ex. not tab delimited)

