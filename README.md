# MALS Supplementary Materials

This repository contains supplementary materials for the paper *A Multi-Agent Approach with Large Language Models for the Single Container Loading Problem*.

MALS is a multi-agent framework for developing a single container loading problem (SCLP) solver. Its development process consists of modular automated development of the search framework and adaptive evolution of class-specific evaluation functions. The resulting standalone solver is MALS-A.

## Contents

| Item | Description |
| --- | --- |
| [MALS-MADSF-Java](src/MALS-MADSF-Java/) | Code for the modular automated development of the search framework. |
| [MALS-AEEF-Java](src/MALS-AEEF-Java/) | Code for problem taxonomy construction and adaptive evolution of class-specific evaluation functions. |
| [MALS-A-Java](src/MALS-A-Java/) | Code for the resulting standalone MALS-A solver. |
| [MALS-A-TSF-Java](src/MALS-A-TSF-Java/) | Code for the baseline solver that uses the MALS-A search framework with the two-stage evaluation function of H2026. |
| [Supplement Materials of MALS in Git.pdf](<Supplement Materials of MALS in Git.pdf>) | Additional algorithm details, experimental results, and agent configurations and prompt templates. |

The development code and the resulting solvers serve different purposes: MALS-MADSF-Java and MALS-AEEF-Java correspond to the two development processes, whereas MALS-A-Java and MALS-A-TSF-Java are solver implementations used in the study.
