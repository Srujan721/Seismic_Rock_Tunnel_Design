# Seismic_Rock_Tunnel_Design

**Excel tool for the support design of rock tunnels under seismic conditions, now continued as the program DARTS**

> [!IMPORTANT]
> **The work on this tool continues in DARTS**, *Design and Analysis of Rock Tunnels under Seismic conditions*.
>
> - Overview and download: https://srujan721.github.io/software/
> - Source code, installer and documentation: https://github.com/Srujan721/DARTS

## About this repository

This repository is Online Resource 1 of the two papers listed under [Papers](#papers). The tunnel supports of the papers were designed with an Excel workbook that implements two Indian Standards:

- **IS 13365 (Part 2): 2019** for the support pressures. From the rock mass quality *Q*, the dimensions of the tunnel, the overburden and the coefficient of peak vertical ground acceleration, the workbook calculates the static and the seismic support pressure of roof and walls. It applies correction factors for overburden (*f*), tunnel closure (*f*′) and time after excavation (*f*″).
- **IS 15026 (Part 1): 2022** for the supports. The capacities of shotcrete, rock bolts and steel ribs are added and compared with the seismic support pressure to give a factor of safety.

## Why the work moved to DARTS

The workbook was made for the tunnels of the papers. DARTS makes the design method of the same two standards available as a program for other tunnels. Compared with the workbook, DARTS

- needs no Excel, and no internet connection once it is installed;
- calculates *Q* from its six parameters and checks the entries;
- compares the design with the standard support patterns of JSCE (2016) and the Q-system support chart of NGI (2025);
- contains the steel sections of IS 808:2021;
- draws the support to scale and in 3D, and writes a report of each design as a PDF;
- is checked against an independent transcription of the two standards, and has numbered versions with a change log.

The equations of the papers (Section 2.4 of the first, Section 2.2 of the second) are in DARTS under *Design, IS Design*. All equations are listed with their clauses in [docs/EQUATIONS.md](https://github.com/Srujan721/DARTS/blob/main/docs/EQUATIONS.md).

## Files

| File | Content |
| --- | --- |
| `IS 13365_Part_2_2019.pdf` | IS 13365 (Part 2): 2019, rock mass quality for the prediction of support pressure, support system and engineering properties |
| `IS15026_Part_1_2022.pdf` | IS 15026 (Part 1): 2022, conventional tunnelling methods |

The workbook itself is not in the repository at present.

## Papers

1. Chalavadi, S., Singh, Y. and Singh, M. (2026). Seismic Fragility Analysis of Rock Tunnels Using Multi-Stripe Analysis. *Rock Mechanics and Rock Engineering*, 59(10), 11785–11811. https://doi.org/10.1007/s00603-026-05375-5
2. Chalavadi, S., Singh, Y. and Singh, M. (2026). Effect of Topographic Amplification on Seismic Vulnerability of Mountain Tunnels Using Multi-stripe Analysis. *Rock Mechanics and Rock Engineering*, 59(11), 13519–13544. https://doi.org/10.1007/s00603-026-05416-z

The supports that were designed are in Table 6 of the first paper and in Table 3 of the second. Please cite the paper whose design you use, and DARTS where you use the program; its citation is given in the [DARTS README](https://github.com/Srujan721/DARTS#citation).

The input files of the seismic hazard analysis of both papers are in [Seismic_Hazard_Assessment_OpenQuake_ver-3.19](https://github.com/Srujan721/Seismic_Hazard_Assessment_OpenQuake_ver-3.19), and the MATLAB script for the demand-to-capacity ratios of the tunnel lining in [MATLAB-Code-for-GTS_NX](https://github.com/Srujan721/MATLAB-Code-for-GTS_NX).

## Licence

No licence has been chosen for this repository, so the [default copyright rules](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) apply. DARTS is released under the MIT License.

## Contact

Questions on the papers or the workbook: [Issues](https://github.com/Srujan721/Seismic_Rock_Tunnel_Design/issues) of this repository. Questions on DARTS: [Issues](https://github.com/Srujan721/DARTS/issues) of DARTS. Web page of the author: https://srujan721.github.io/
