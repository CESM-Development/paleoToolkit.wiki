## Welcome to the paleoToolkit wiki

## [Paleo FAQs](http://www.cesm.ucar.edu/models/paleo/faq/)

***

## INTRODUCTION

***

This document describes the tools and procedures for creating a paleoclimate simulation in the fully coupled (all active components) NCAR CESM model release series CESM1.2. Using the CESM1 model for paleoclimate modeling requires complex, multi-step modifications to the input and forcing files used by the model, particularly for Deep Time simulations where continental configurations have changed. We provide tools and examples of the process used to create paleoclimate simulations using the computing resources at the National Center for Atmospheric Research (NCAR). These tools are developed on the computing resources at NCAR and we strive to keep pace with the current version of the CESM1 model. Therefore, researchers may need to modify these procedures to accommodate the version of the CESM1 model they are using, or for the computer resources available on their home machines. This document is to be used as a guide; researchers are ultimately responsible for modifying the process to accommodate their time period of interest as well as adapting the tools to their available computer resources. These tools are based on CESM1(CAM5/CLM4.0) as the default configuration for CESM. To gain more understanding about the CESM1 component models and input files, see the CESM1 documentation http://www2.cesm.ucar.edu/.

Throughout this User's Guide we differentiate between the procedures required to create (1) near-modern (e.g., Quaternary, Pliocene) or (2) Deep-Time (pre-Quaternary) model simulations. In near-modern simulations, the continents are in their present-day positions, and the land/sea masks do not require significant modification. Quaternary modelers are often able to use existing forcing files to simulate past climate. By contrast, deep-time simulations require drastic modifications to the land/sea mask, and the modeler is responsible for providing the orographic/bathymetric maps for their geologic period of interest.

This document assumes a default fully coupled CESM1 configuration. We do not describe the creation of the forcing files used in Data Model components or in stand-alone component model runs. To gain more understanding about the CESM1 component models and input files, see the CESM1 Documentation.
