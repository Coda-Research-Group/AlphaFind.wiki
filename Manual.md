<img width="970" alt="logo" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/4dc406a7-fe65-4522-a8a4-e5852790d97b">

# Overview

**[AlphaFind](https://alphafind.fi.muni.cz)** is a web-based search engine that allows for structure-based search of the entire AlphaFold Protein Structure Database \[Varadi2022\]. Uniprot ID, PDB ID, or Gene Symbol is accepted as input – AlphaFind will return the most similar proteins found within AlphaFold DB, with an option to perform additional search in order to extend and refine the results further. The search results are grouped by their source organism and displayed along with their TM-Score and RMSD measures (relative to the query protein). If the result proteins are experimentally found, we provide all associated PDB IDs. The 3D visualizations of the structural overlap of the proteins are provided using NGL Viewer, and the additional filters at the top of the results table can be used to find specific organisms or Uniprot IDs.

The application consists of three pages: the Main page, the Calculation progress page, and the Results page.

## Main page

<img width="1915" alt="main-page" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/208fea63-f202-4b78-875f-f26c5d800567">

The main page features a search bar and three sample use cases demonstrating the application's functionality. Clicking the search icon (<img width="20" alt="Screenshot 2023-12-18 at 10 26 28" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/665bdf25-6d1c-4453-bf90-de42ddbb3d99">) initiates the search for the 50 structurally similar structures relative to the queried protein. The user is then redirected to the Calculation progress page.

### Supported identifiers

The application accepts either **UniProt ID** (UniProt \[UniProt2019\] accession number) or **PDB ID** (Protein Data Bank \[PDB2000\] accession number) or **Gene Symbol**.

Examples of UniProt IDs accepted by **AlphaFind** are A0A346LI80, I1VZV6, P10632, or P25687. Using UniProt entry name (e.g., A0A159JYF7_9DIPT, AUX1_ARATH, F4HT52_ARATH) or UniProt accession number with identification of fragments (e.g., Q8WZ42-F1, Q8WZ42-F2) is not supported by **AlphaFind**.

Additionally, the user can input PDB ID or Gene Symbol, which is automatically translated into a UniProt ID. Examples of PDB IDs accepted by **AlphaFind**: 12AS, "12AS:A". By default, chain ":A" is used when no chain is specified. Gene Symbol examples: "HBA" and "NLGN1".

## Calculation progress page

All requests are queued by default, meaning that the response time depends on the current number of requests the server is processing.

* When the load on the application is low, the query is usually answered within seconds or possibly tens of seconds, and a simple loading page is shown (the figure below).

<img width="1934" alt="Screenshot 2024-01-11 at 10 17 48" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/673089bf-3b90-462c-93e7-61c0815693f7">

* When the demand for the application rises, it offers the user detailed information about their request and its state. This page (see the figure below) informs the user how the search proceeds:
  1. The position of the query in the queue.
  2. An estimate of how long until the results will be ready.
  3. A link where the results will be stored once the search is complete.

<img width="1934" alt="Screenshot 2024-01-11 at 10 18 18" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/04e1d276-24b5-44ca-97b2-be080a175ef6">

### Details of the search process

The search itself is a three-stage process:

* The entire AlphaFold DB is searched using an extremely fast machine learning model presented in \[Slaninakova2021\], returning a candidate set of 1000 similar structures.
* The candidate set is sorted using an approximate filtering step described in \[Olha2022\], and the required number of top results is selected as the answer. The answer contains 50 structures by default, but this number can be extended by the user, all the way up to the entire set of 1000 structures returned by the first step.
* All the similarity metrics are calculated, and the answer is sorted according to the column chosen by the user (by default, TM-score). This is the most computationally expensive step.

## Results page

<img width="1915" alt="results-P69905" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/ef115d27-d0f1-4c4a-b393-4a62a814ac9e">

The Results page provides information about the query protein and the results. The top part contains additional details about the query protein, such as the name of the protein and organism, a link to UniProt DB, and the search time.

The results are organized in a table below, where the most similar proteins are grouped according to the name of the source organism. The table rows can be expanded using (<img width="15" alt="Screenshot 2023-12-18 at 10 28 06" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/34546ee9-dee6-4f97-a92e-2eb0d81859b3">), to show the particular proteins within a specific organism. The UniProt ID and similarity metrics displayed next to the organism's name correspond to the most similar protein found in that organism.

The result table consists of seven columns:

* **Organism** – The name of the source organism.
* **UniProt ID** – UniProt \[UniProt2019\] accession number.
  * If experimental structures corresponding to the UniProt ID are found, the following icon appears next to the UniProt ID: <img width="45" alt="Screenshot 2024-04-08 at 10 28 06" src="https://github.com/Coda-Research-Group/AlphaFind/assets/9000778/aa966eb4-8db0-4f4a-a41b-3e4e03d852a4">, where "316" denotes the number of experimental structures found. Upon clicking on it, a pop-up with the PDB IDs of the experimental structures appears:

     <img width="400" alt="Screenshot 2024-04-08 at 12 28 06" src="https://github.com/Coda-Research-Group/AlphaFind/assets/9000778/5e968a83-e57d-43cf-99ea-3e75c7bb00ec">

* **Global Similarity**
  * **TM-Score** – Template modeling score, a global measure of similarity between two protein structures. TM-scores, as well as the other similarity metrics in this table, are calculated using US-align \[Zhang2022\].
* **Local Similarity**
  * **RMSD _(Å)_** – Local measure of distance between the 3D coordinates of the aligned Cα atoms -- the unaligned portions of the structures are disregarded.
  * **Aligned Residues** – Portion of the aligned residues, relative to the total length of the query protein.
* **Sequence Identity** – Portion of identical amino acid residues within the two aligned sequences, relative to the length of the query protein.
* **Superposition**
  * The first button (<img width="20" alt="Screenshot 2023-12-18 at 10 28 10" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/33660da7-0e18-472c-aba4-febf551579d4">) invokes a panel showing the structural overlap of the query protein and the chosen protein (see Alignment visualization section).
  * The second button (<img width="20" alt="Screenshot 2023-12-18 at 10 28 13" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/905c6591-134b-4081-9db3-c8c7b99e462f">) initiates a search process for the chosen protein in a separate browser tab. The search follows the same workflow, beginning on the Calculation progress page with the newly selected protein.

### Alignment visualization

**AlphaFind** integrates NGL Viewer \[Rose2016\] to show the structural overlaps of the proteins. The query protein is displayed in yellow color, while the selected similar protein is in blue. The user can hide the customization section by clicking the icon (<img width="20" alt="Screenshot 2024-01-15 at 08 11 19" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/2e396869-b0e0-4245-9a11-0b9d5ee9b9f5">) in the top left corner. To expand the view to the whole screen, use the toggle fullscreen button (<img width="20" alt="Screenshot 2024-01-15 at 08 14 02" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/8c6dc6a3-5dc2-4d6a-995c-3f718b9b0d68">).

<img width="814" alt="alignment-1" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/1a5026e2-d0e9-46f4-84e9-822ef8713846">


<br>
<br>

The user can adjust the opacity of the displayed proteins or hide a protein entirely.

<img width="823" alt="alignment-2" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/73360df3-7b93-48e5-9ae0-4580e119a4ef">


<br>
<br>

In the latter case, the color of the remaining protein is adjusted to better show its structure.

<img width="820" alt="alignment-3" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/568d9566-4829-43e8-9983-99c27d50d5fa">


<br>
<br>

The user can select from six distinct visualization modes: **Cartoon**, **Surface**, **Ball + Stick**, **Spacefill**, **Trace**, and **Licorice**.

<img width="826" alt="alignment-4" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/029e1f67-0cf5-4dbe-adb3-3fea22e93e03">



### Exporting results

At the bottom of the page, on the right side, the user can find the "Export all to CSV" button to export the found information into a file in CSV format.

<img width="1386" alt="Screenshot 2024-01-11 at 10 56 56" src="https://github.com/Coda-Research-Group/AlphaFind/assets/2158418/d5cad639-9f8c-4999-a3c8-6a2e37ee60f4">

The CSV contains the following columns: _UniProtID, Name, Organism, TM-Score, RMSD, Aligned Residues, Taxonomy ID, Experimental PDB IDs, Sequence, Gene, Is Reviewed (SwissProt)_


## Features and limitations

* The application uses US-align \[Zhang2022\] to align the proteins and to calculate the TM-Score, RMSD, and sequential identity.
* The application uses AlphaFoldDB files in version 3, before the v4 update from November 2022, which improved predictions for <span dir="">\~</span>4% of structures.
* The results provided by AlphaFind are approximate; the engine can not guarantee that the best possible results for a given query will be found.

## Browser compatibility

| OS | Version | Chrome | Firefox | Edge | Safari |
|----|---------|--------|---------|------|--------|
| Linux | Ubuntu 20.04 | 120.0.6099.109 | 120.0.1 | N/A | N/A |
| Windows | 10 | 120.0.6099.109 | 120.0.1 | 120.0.2210.61 | N/A |
| MacOS | Sonoma 14.2 | 120.0.6099.109 | 120.0.1 | N/A | 17.2 |

## Bug reporting

If you encounter an error or have an idea for an improvement, please send a report to David Procházka (davidprochazka@mail.muni.cz) or open a GitHub issue. Thank you!

## References

* \[Varadi2022\] Varadi, M., Anyango, S., Deshpande, M., Nair, S., Natassia, C., Yordanova, G., ..., Velankar, S. (2022). AlphaFold Protein Structure Database: massively expanding the structural coverage of protein-sequence space with high-accuracy models. **Nucleic acids research**, 50(D1), D439-D444.
* \[UniProt2019\] UniProt Consortium. (2019). UniProt: a worldwide hub of protein knowledge. **Nucleic acids research**, 47(D1), D506-D515.
* \[PDB2000\] H.M. Berman, J. Westbrook, Z. Feng, G. Gilliland, T.N. Bhat, H. Weissig, I.N. Shindyalov, P.E. Bourne, The Protein Data Bank (2000) **Nucleic Acids Research** 28: 235-242..
* \[Rose2016\] Rose, A. S., Bradley, A. R., Valasatava, Y., Duarte, J. M., Prlić, A., & Rose, P. W. (2016, July). Web-based molecular graphics for large complexes. In **Proceedings of the 21st international conference on Web3D technology** (pp. 185-186).
* \[Zhang2022\] Chengxin Zhang, Morgan Shine, Anna Marie Pyle, Yang Zhang. US-align: Universal Structure Alignment of Proteins, Nucleic Acids and Macromolecular Complexes. **Nature Methods**, 19: 1109-1115 (2022)
* \[Slaninakova2021\] Slanináková, T., Antol, M., Olha, J., Kaňa, V., & Dohnal, V. (2021). Data-driven learned metric index: an unsupervised approach. In **Similarity Search and Applications: 14th International Conference, SISAP 2021**, Dortmund, Germany, September 29–October 1, 2021, Proceedings 14 (pp. 81-94). Springer International Publishing.
* \[Olha2022\] Olha, J., Slanináková, T., Gendiar, M., Antol, M., & Dohnal, V. (2022). Learned Indexing in Proteins: Substituting Complex Distance Calculations with Embedding and Clustering Techniques. In **International Conference on Similarity Search and Applications** (pp. 274-282). Cham: Springer International Publishing.Welcome to the AlphaFind wiki!
