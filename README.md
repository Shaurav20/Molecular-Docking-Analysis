# Molecular-Docking-Analysis

## Project Overview

This repository documents a **structure-based molecular docking study** performed using **AutoDock Vina** to investigate the binding of the small-molecule ligand **ML346** (PDB ligand code: **5TI**) with the protein target **7V6K**, obtained from the **RCSB Protein Data Bank**.

The workflow includes **environment setup using WSL, protein and ligand preparation, active-site identification, grid box definition, docking execution, re-docking validation, and RMSD-based pose comparison**.

## Project Structure
```
├── README.md

├── cleaned\_7V6K.pdbqt

├── ML346\_refined.pdbqt

├── 5TI\_refined.pdbqt

├── dockresult.pdbqt

├── dockresult2.pdbqt

├── dockresult3.pdbqt

├── docklog.log
```

## Software and Tools Used

*   **PyMOL** – Protein/ligand visualization and coordinate extraction
*   **AutoDock Vina** – Molecular docking engine
*   **MGLTools / AutoDock Tools 1.5.7** – Protein and ligand PDBQT preparation
*   **Open Babel** – File format conversion and 3D structure generation
*   **Avogadro** – Ligand geometry refinement
*   **WSL (Ubuntu)** – Linux execution environment on Windows
*   **PubChem** – Ligand structure source

## Computational Environment

Core operations in this study were performed inside **Windows Subsystem for Linux (WSL)** running **Ubuntu**, ensuring compatibility with AutoDock Vina, Open Babel, and MGLTools.

**WSL Installation**

1.  Open **PowerShell as Administrator**
2.  Run:
```
wsl --install
```
1.  Restart the system if prompted

This installs **WSL 2** with **Ubuntu** as the default distribution.

**Ubuntu Setup**

sudo apt update && sudo apt upgrade -y

**Tool Installation (Inside WSL)**
```
sudo apt install openbabel vina -y
```
Verify:
```
obabel -h

vina --help
```
**Windows-WSL File Access**

Windows drives are accessible in WSL at:
```
/mnt/c/

/mnt/d/
```
All protein, ligand, and configuration files were stored on the Windows filesystem and accessed from WSL during execution.

## Avogadro: Role and Functionality

**Avogadro** was used for **ligand inspection and geometry refinement** prior to docking.

**Functionalities Used**

*   Geometry optimization to remove steric clashes
*   Verification of bond orders and aromaticity
*   Minimization of the ligand energy
*   Manual inspection of ligand conformation

**Importance of Avogadro Refinement**

Ligands converted directly from SDF or MOL2 formats may:

*   Lose stereochemical integrity
*   Show distorted geometries
*   Lead to incorrect rotatable bond assignment

Refinement in Avogadro improved **pose stability, docking consistency, and reproducibility**.

## Protein Preparation

1.  Downloaded **PDB ID: 7V6K** from RCSB.
2.  Opened structure in **PyMOL**.
```
# Remove unnecessary components:

remove chain B

remove resn MG

# Identify bound ligand:

select ligand, resn 5TI

# Identify interacting residues within 4 Å:

select contacts, (byres (ligand around 4.0)) and polymer.protein

iterate (contacts), print(resi, resn, name)

# Key Interacting Residues - His142, Cys208, Arg216

# Remove ligand and save cleaned protein:

remove resn 5TI

save cleaned\_7V6K.pdb
```
1.  Converted protein to **PDBQT** using **MGLTools / AutoDock Tools 1.5.7**:
    1.  Deleted water and removed the non-protein components
    2.  Highlighted and repaired the missing atoms and dismissed those atoms
    3.  Added hydrogens on the polar atoms
    4.  Assigned Collman charges
    5.  Saved as cleaned\_7V6K.pdbqt

## Active Site Identification and Grid Box Definition

**Residue Selection**
```
select catalytic\_triad, resi 142+208+216

show sticks, catalytic\_triad

color red, catalytic\_triad
```
**Coordinate Extraction**
```
cmd.iterate\_state(

1,

"catalytic\_triad",

"print('%s%s: X=%.3f, Y=%.3f, Z=%.3f' % (resn, resi, x, y, z))"

)
```
**Grid Box Center (Manually Calculated)**
```
center\_x = 21.706

center\_y = -8.587

center\_z = 41.930
```

## Ligand Preparation - ML346 (PubChem)

1.  Downloaded **ML346 (SDF)** from PubChem.
2.  Generated 3D coordinates in mol2 format using Open Babel (WSL):
```
obabel ML346.sdf -O ML346.mol2 --gen3d -h
```
1.  Refined ligand geometry in **Avogadro**.

In Avogadro, after loading the ligand molecule, the force field is set to MMFF94. The number of steps is set to 1000, the algorithm is set to steepest descent, and in the extensions, optimize geometry is set. The file is saved in mol2 format.

1.  Converted to PDBQT format using **AutoDock Tools 1.5.7** or Open Babel:
```
obabel ML346\_refined.mol2 -O ML346\_refined.pdbqt
```

## Docking Configuration

config.txt
```
receptor = cleaned\_7V6K.pdbqt

ligand = ML346\_refined.pdbqt

center\_x = 21.706

center\_y = -8.587

center\_z = 41.930

size\_x = 25

size\_y = 25

size\_z = 25

exhaustiveness = 8

num\_modes = 9

energy\_range = 4
```

## Docking Execution (WSL)
```
/usr/local/bin/vina --config config.txt --out dockresult.pdbqt > docklog.log 2>&1
```
A favorable docking score was obtained for ML346.

## Docking Validation and Pose Comparison

1.  Loaded crystallographic complex and docked pose in PyMOL:
```
fetch 7V6K

load dockresult.pdbqt
```
1.  Compared docked pose with native ligand (5TI).
2.  Observed **significant spatial overlap**, indicating correct binding orientation.

## Re-Docking of Native Ligand (5TI)

**Using Refined SDF Structure**
```
obabel 5TI.sdf -O 5TI.mol2 --gen3d -h

obabel 5TI\_refined.mol2 -O 5TI\_refined.pdbqt
```
Initial docking produced suboptimal results.

**Using PDB-Derived Ligand Coordinates**
```
obabel AuthA.mol2 -O AuthA.pdbqt

/usr/local/bin/vina --config config.txt --out dockresult3.pdbqt > docklog3.log 2>&1
```
This approach yielded **improved affinity and better pose alignment**.

## Results Summary

*   Active site residues were correctly identified and encompassed within the defined grid box.
*   The docked ligand **ML346** showed significant overlap with the crystallographic ligand, indicating accurate binding pose prediction.
*   Re-docking of the crystallographic ligand validated the grid box placement and docking parameters.
*   Docking results were analyzed by examining the generated **dockresult.pdbqt** files and corresponding **dock log text files**, where **binding affinity (kcal/mol)** as well as **RMSD lower bound (RMSD l.b.)** and **RMSD upper bound (RMSD u.b.)** values were evaluated.
*   The docking protocol demonstrated good reproducibility and structural consistency across docking runs.

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute this code with appropriate attribution.

## Author
Shaurav Bhattacharyya

- GitHub: @Shaurav20 (https://github.com/Shaurav20)
- LinkedIn: Shaurav Bhattacharyya (https://www.linkedin.com/in/shaurav-bhattacharyya-a347b5156/)
- Email: shaurav.feb@gmail.com

## Acknowledgements

- RCSB Protein Data Bank for providing the protein structure 7V6K

- PubChem for the ligand structure ML346

- AutoDock Vina for the docking engine

- PyMOL, Open Babel, Avogadro, and MGLTools for molecular preparation and visualization
