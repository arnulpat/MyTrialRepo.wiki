![](RackMultipart20230223-1-5vkfrm_html_77c11ccb7b545045.jpg)

## **GENERAL MANUAL**

## **DASCO**

_SERT METAL TECHNOLOGY_
##

general manual 

Installation manual 

dasconf user manual 

dasco server user manual

dascop user manual

daslog user manual

dascan user manual

dasco snap user manual

DASFID user manual

dASFIDTOOL user manual

dASEVAL user manualo

dASTRANSLATOR user manual

# **DASCO**

## **Billet bloom slab strip caster**

User manual:
##

## **v**

## **2.1.0.0**

| **Document reference :** | DASEVAL user manual |
| --- | --- |
| **Creation date :** | October, 31st 2015 |
| **Writer :** | DJ |
| **Revision** | **Date : Revised page :** |
| **2.0.6.4** | 2015.08.31 Update version number |
| **2.0.7.0** | 2015.12.16 Update version number |
| **2.0.7.2** | 2016.03.12 Update version number |
| **2.0.7.3** | 2016.06.01 Update version number |
| **2.0.7.4** | 2016.08.25 Update version number |
| **2.0.7.5** | 2016.11.16 Update version number |
| **2.0.7.6** | 2017.01.04 Update version number |
| **2.1.0.0** | 2017.10.13 Update with Windows 10 compatibility |

Drawings and pictures are not contractual. All dimensions are in mm.SERT reserves the right to modify the equipment supplied to an equal or better specification. This document is strictly confidential and contains important information about SERT METAL equipment and know-how. It cannot be transmitted to any person outside the addressee's company

# I.Contents

[I.Contents 2](#_Toc495656799)

[II.REQUIREMENTS 3](#_Toc495656800)

[III.Presentation 4](#_Toc495656801)

[1.Presentation 4](#_Toc495656802)

[2.Hardware architecture 4](#_Toc495656803)

[3.Software architecture 5](#_Toc495656804)

[IV.Installation 6](#_Toc495656805)

[1.Hardware 6](#_Toc495656806)

_[a.](#_Toc495656807)__Basic hardware setup 6_

_[b.](#_Toc495656808)__Hardware installation for video acquisition (DASCO SNAP) 6_

[2.Software 7](#_Toc495656809)

_[a.](#_Toc495656810)__Installation procedure 7_

_[b.](#_Toc495656811)__Related documentation 7_

[V.Backup files 8](#_Toc495656812)

[1.Hardware 8](#_Toc495656813)

[2.Software 8](#_Toc495656814)

[VI.Recommended spare parts 9](#_Toc495656815)

# II.REQUIREMENTS

| **IMPORTANT** |
| --- |
|
| |
|
| |
|
## **DASCO is compatible with:**

## **Windows 7 32bits (x86)**

## **Windows 7 64bits (x64)**

## **Windows 10 64bits (x64)**

 |

# III.Presentation

## 1.Presentation

The DASCO supervisory system is the man-machine interface developed by SERT / VESUVIUS for the continuous casting machines.

It is designed to be installed in the control room.

The DASCO can be coupled to several strands (6 maximum).

It features 3 password-protected access levels, except for the operator level.

From the DASCO, the user can:

- Select a production recipe
- See the main parameters during the casting sequence
- View an alarm
- Analyze recorded data

## 2.Hardware architecture

![Shape1](RackMultipart20230223-1-5vkfrm_html_f255367e864e145e.gif)

## 3.Software architecture

![Shape2](RackMultipart20230223-1-5vkfrm_html_c77f9d89ee403964.gif)

**APPGUARG** check which applications are running and start applications which don't run.

**DASCO Server** ensures the exchange of data between the PC and the strand PLC(s).

**DASCONF** is the supervisory system's configuration tool.

**DASCOP** is the man-machine interface program.

**DASLOG** is the data acquisition program.

**DASEVAL** is the alarm/event management and acquisition program.

**DASCAN** is the data analysis program.

**DASCO**** Snap** is the video image acquisition program.

**DASFID** is the actuator preventive maintenance tool

**DASTRANLANTOR** is the translation tool

# IV.Installation

## 1.Hardware

The hardware must be installed before installation of DASCO supervisory system.Refer to the following documents according to the hardware used:

### a.Basic hardware setup

| **Supplier** | **Reference** | **Installation procedure** |
| --- | --- | --- |
| Applicom | PCU2000ETH | APPLICOM PCU2000ETH Installation Manual |
| General Electric | EGD OPC Server | EGD OPC SERVER Installation Manual |
| Hilscher | 1700-430 NL-MPI | HILSCHER 1700-430 Installation Manual |
| Mitsubishi | OPC Server 6.01 | MITSU OPC 6.01 Installation Manual |
| National Instruments | FieldPoint | NI FieldPoint 2\_0 Installation Manual |
| Rockwell | RSLINX PRO | RSLINX Pro Installation Manual |
| RS485 USB converter |
 | RS485 USB converter Installation Manual |
| Schneider | OFS | SCHNEIDER OFS Installation Manual |
| Siemens | SIMATIC NET | SIMATIC NET Installation Manual |
| Weidmuller | IE-CS-2TX-1IE-CS-2TX-2 | Serial To Ethernet Converter Installation Manual |

### b.Hardware installation for video acquisition (DASCO SNAP)

If your system includes a video acquisition board, you must install the following components.

| **Supplier** | **Reference** | **Installation procedure** |
| --- | --- | --- |
| National Instruments | PCI 1409/ 1410NI Vision 2017 | NI IMAQ PCI 1409 Installation Manual. |
| Pleora | PT1000 ANL2-6 | Pleora PT1000 ANL2-6 Installation Manual |
| Euresys | Grablink series, Domino series, Picolo series | EURESYS PICOLO Installation Manual |

## 2.Software

### a.Installation procedure

| **Supplier** | **Reference** | **Installation procedure** |
| --- | --- | --- |
| SERT / VESUVIUS | DASCO | DASCO Installation Manual |

### b.Related documentation

| **Supplier** | **Reference** | **Documents** |
| --- | --- | --- |
| SERT / VESUVIUS | DASCONF | DASCONF User Manual |
|
 | DASCO Server | DASCO Server User Manual |
|
 | DASCOP | DASCOP User Manual |
|
 | DASLOG | DASLOG User Manual |
|
 | DASEVAL | DASEVAL User Manual |
|
 | DASCAN | DASCAN User Manual |
|
 | DASCO Snap | DASCO Snap User Manual |
|
 | DASFID | DASFID User Manual |
|
 | DASFIDTOOL | DASFIDTOOL User Manual |
|
 | DASTRANSLATOR | DASTRANSLATOR User Manual |

# V.Backup files

The following paragraphs represent the list of information that should be backed up in a secure location in order to rapidly restore the PC in case of a failure.

## 1.Hardware

| **Supplier** | **Reference** | **Documents** |
| --- | --- | --- |
| Applicom | PCU2000ETH | Directory: DASCO\_SERVER\_Configuration |
| Hilscher | 1700-430 NL-MPI | File: Hilscher\_NetLink.nd |
| National Instruments | IMAQ PCI 1409 | Files: img\_setup\_PCI-1409.iid SERT\_CCIR(1409).icd |
| National Instruments | FieldPoint | File: \*.iak |
| Rockwell | RsLinx PRO | File: DASCO.RSX |
| Schneider Electric | OPC Factory Server | File: Backup-YYYYMMDD.xml |
| Mitsubishi | OPC Server 6.01 | File: MXConfigurator\_CCM.mdb |
| Siemens | SIMATIC NET | Files: pcst\_1.xdb YYYYMMDD\_OPC\_SERVER.opf |
| Pleora | PT1000 ANL2-6 | File: PT1000.xml |
| Weidmuller | IE-CS-2TX-1IE-CS-2TX-2 | File: No |

## 2.Software

| **Supplier** | **Reference** | **Documents** |
| --- | --- | --- |
| SERT / VESUVIUS | APPGUARD | **Installation directory files:** APPGUARD.INI |
| SERT / VESUVIUS | DASCOPDASCO\_SERVERDASLOGDASFIDDASFIDTOOLDASEVALDASTRANSLATOR | **Windows registry** \\HKEY\_LOCAL\_MACHINE\SERT\UCN \\HKEY\_LOCAL\_MACHINE\SERT\Dictionary **Installation directory files:** DASCOP.INI, DASCO\_SERVER.INI, DASLOG.INI, DASEVAL.ini, DASFID.ini,DASFIDTOOL.ini,DASTRANSLATOR.ini StrandX\_InLineFreqAnalysis.iniTranslations.sqlite |
| SERT / VESUVIUS | DASCONF | **Windows registry** \\HKEY\_LOCAL\_MACHINE\SERT\UCN **Installation directory files:** DASCONF.INI |
| SERT / VESUVIUS | DASCAN | **Installation directory files:** DASCAN.INI, STATISTICS.INITranslations.sqlite |
| SERT / VESUVIUS | DASCO **\_** SNAP | **Installation directory files:** AnalyseImage00.ini, AnalyseImage01.ini AnalyseImage02.ini, AnalyseImage03.ini AnalyseImage04.ini, Config.ini, CS5600Config.iniICCSERT.ini, STATISTICS.INI, |
| SERT / VESUVIUS | PICOLO Acquisition | **Installation directory files:** PicoloAcquisition.INI |

# VI. Recommended spare parts

| **Item** | **Designation** |
| --- | --- |
| 1 | DASCO CPU (central processing unit) with software package (ready for data acquisition, data storage and data analysis, without license) |
| 2 | Hard drive preloaded with adequate software (plug and play) (without license) |

**Additional hardware**

|
 | **Supplier** | **Reference** |
 |
| --- | --- | --- | --- |
|
 | **Communication card** |
 |
 |
|
 | Applicom | PCU2000ETH | Uni TE / Modbus |
|
 | Hilscher | 1700-430 NL-MPI | PROFIBUS / MPI |
|
 | **Video acquisition card** |
 |
 |
|
 | National Instruments | IMAQ PCI 1409/1410 | VIDEO |
|
 | Pleora | PT1000 ANL2-6 | VIDEO |
|
 | Euresys | Grablink series,Domino series,Picolo series | VIDEO |

Note: Hardware installation at charge of the user

**S ![](RackMultipart20230223-1-5vkfrm_html_336cb4ef34192cb6.png) ERT METAL 3 avenue de l'Europe. 69150 Décines. France. Ph: +33.4.7826.5050. Fax: +33.4.7841.4000. contact@sert-metal.com.**

**www.sert-metal.com - Member of VESUVIUS group - www.vesuvius.com**