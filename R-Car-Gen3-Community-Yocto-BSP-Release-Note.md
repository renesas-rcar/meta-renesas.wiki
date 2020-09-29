**Table of Contents**
=================

* [Yocto v4.1.0   Yocto Project 3.1.2](#yocto-v410--yocto-project-312)
* [Yocto v3.21.0   Yocto Project 3.1](#yocto-v3210--yocto-project-31)
* [Yocto v3.21.0   Yocto Project 3.0](#yocto-v3210--yocto-project-30)
   * [Yocto Project 3.0 release (Tag: yocto-3.0)](#yocto-project-30-release-tag-yocto-30)
   * [Yocto Project 3.0 Milestone 2 (Tag: M2)](#yocto-project-30-milestone-2-tag-m2)
* [Yocto v3.21.0   Yocto Project 2.6.2](#yocto-v3210--yocto-project-262)
* [Yocto v3.19.0   Yocto Project 2.7](#yocto-v3190--yocto-project-27)
* [Yocto v3.19.0   Yocto Project 2.6.2](#yocto-v3190--yocto-project-262)
* [Yocto v3.15.0   Yocto Project 2.5.2](#yocto-v3150--yocto-project-252)
* [Yocto v3.15.0   Yocto Project 2.6](#yocto-v3150--yocto-project-26)
* [Yocto v3.9.0   Yocto Project 2.5.1](#yocto-v390--yocto-project-251)

***

# Yocto v4.1.0 + Yocto Project 3.1.2

Community Yocto BSP package v4.1.0 based on YP3.1.2 (Dunfell).

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 9.3
Wayland/Weston | 1.18.0/8.0.0
mesa| 20.0.2
libdrm | 2.4.101
GStreamer | 1.16.2
Kernel Ver | LTSI 5.4.0 (BSP v4.0.0)
glibc | 2.31
systemd | 244.3

* R-Car Gen3 Evaluation Software Packages for Yocto v4.1.0 and Wayland 1.18.0/Weston 8.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston8-20200923.zip](https://www.renesas.com/us/en/software/D6004599.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston8-20200923.zip](https://www.renesas.com/us/en/software/D6004600.html)

To download all layers:

```bash
repo init -b master -m dunfell-dev_v4.1.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

# Yocto v3.21.0 + Yocto Project 3.1

Community Yocto BSP package v3.21.0 based on YP3.1 (Dunfell).

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 9.3
Wayland/Weston | 1.18.0/8.0.0
mesa| 20.0.2
libdrm | 2.4.100
GStreamer | 1.16.2
Kernel Ver | LTSI 4.14.75 (BSP v3.9.9)
glibc | 2.31
systemd | 244.3

* R-Car Gen3 Evaluation Software Packages for Yocto v3.21.0 and Wayland 1.18.0/Weston 8.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston8-20191206.zip](https://www.renesas.com/br/en/software/D6004336.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston8-20191021.zip](https://www.renesas.com/br/en/software/D6004337.html)

To download all layers:

```bash
repo init -b master -m dunfell-dev_v3.21.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

# Yocto v3.21.0 + Yocto Project 3.0

## Yocto Project 3.0 release (Tag: yocto-3.0)

Community Yocto BSP package v3.21.0 based on YP3.0 (Zeus).

* Major software components revision:

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 9.2
Wayland/Weston | 1.17.0/7.0.0
mesa| 19.1.6
libdrm | 2.4.85
GStreamer | 1.16.0
Kernel Ver | LTSI 4.14.75 (BSP v3.9.7)
glibc | 2.30
systemd | 243

* R-Car Gen3 Evaluation Software Packages for Yocto v3.21.0 and Wayland 1.17.0/Weston 7.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston7-20191206.zip](https://www.renesas.com/br/en/software/D6004107.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston7-20191021.zip](https://www.renesas.com/br/en/software/D6004167.html)

To download all layers:

```bash
repo init -b master -m zeus-dev_v3.21.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

## Yocto Project 3.0 Milestone 2 (Tag: M2)

Community Yocto BSP package v3.21.0 based on YP3.0_M2 {2.8_M2} (Zeus).

* Major software components revision:

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 9.1
Wayland/Weston | 1.17.0/6.0.0
mesa| 19.1.1
libdrm | 2.4.85
GStreamer | 1.16.0
Kernel Ver | LTSI 4.14.75 (BSP v3.9.6)
glibc | 2.29
systemd | 242

* R-Car Gen3 Evaluation Software Packages for Yocto v3.21.0 and Wayland 1.17.0/Weston 6.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston6-20190802.zip](https://www.renesas.com/br/en/software/D6003956.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston6-20191021.zip](https://www.renesas.com/br/en/software/D6004028.html)

To download all layers:

```bash
repo init -b master -m zeus-dev-M2_v3.21.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

# Yocto v3.21.0 + Yocto Project 2.6.2

Community Yocto BSP package v3.21.0 based on YP2.6.2 (Thud).

* Major software components revision:

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 8.2
Wayland/Weston | 1.16.0/5.0.0
mesa| 18.1.9
libdrm | 2.4.85
GStreamer | 1.14.4
Kernel Ver | LTSI 4.14.75 (BSP v3.9.7)
glibc | 2.28
systemd | 239

* R-Car Gen3 Evaluation Software Packages for Yocto v3.21.0 and Wayland 1.16.0/Weston 5.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston5-20190802.zip](https://www.renesas.com/br/en/software/D6003914.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston5-20191021.zip](https://www.renesas.com/br/en/software/D6004027.html)

To download all layers:

```bash
repo init -b master -m thud-dev_v3.21.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

# Yocto v3.19.0 + Yocto Project 2.7

Community Yocto BSP package v3.19.0 based on YP2.7 (Warrior).

* Major software components revision:

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 8.3
Wayland/Weston | 1.17.0/5.0.0
mesa| 19.0.1
libdrm | 2.4.85
GStreamer | 1.14.4
Kernel Ver | LTSI 4.14.75 (BSP v3.9.4)
glibc | 2.29
systemd | 241

* R-Car Gen3 Evaluation Software Packages for Yocto v3.19.0 and Wayland 1.17.0/Weston 5.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston5-20190516.zip](https://www.renesas.com/br/en/software/D6003818.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston5-20190516.zip](https://www.renesas.com/br/en/software/D6003819.html)

To download all layers:

```bash
repo init -b master -m warrior-dev_v3.19.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

# Yocto v3.19.0 + Yocto Project 2.6.2

Community Yocto BSP package v3.19.0 based on YP2.6.2 (Thud).

* Major software components revision:

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 8.2
Wayland/Weston | 1.16.0/5.0.0
mesa| 18.1.9
libdrm | 2.4.85
GStreamer | 1.14.4
Kernel Ver | LTSI 4.14.75 (BSP v3.9.4)
glibc | 2.28
systemd | 239

* R-Car Gen3 Evaluation Software Packages for Yocto v3.19.0 and Wayland 1.16.0/Weston 5.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston5-20190516.zip](https://www.renesas.com/br/en/software/D6003818.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston5-20190516.zip](https://www.renesas.com/br/en/software/D6003819.html)

To download all layers:

```bash
repo init -b master -m thud-dev_v3.19.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

# Yocto v3.15.0 + Yocto Project 2.5.2

Community Yocto BSP package v3.15.0 based on YP2.5.2 (Sumo).

* Major software components revision:

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 7.3
Wayland/Weston | 1.14.0/3.0.0
mesa| 17.3.8
libdrm | 2.4.85
GStreamer | 1.12.4
Kernel Ver | LTSI 4.14.75 (BSP v3.9.2)
glibc | 2.27.0
systemd | 237

* R-Car Gen3 Evaluation Software Packages for Yocto v3.15.0 and Wayland 1.14.0/Weston 3.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston3-20190320.zip](https://www.renesas.com/br/en/software/D6003609.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston3-20190320.zip](https://www.renesas.com/br/en/software/D6003610.html)

To download all layers:

```bash
repo init -b master -m sumo-dev_v3.15.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

# Yocto v3.15.0 + Yocto Project 2.6

Community Yocto BSP package v3.15.0 based on YP2.6 (Thud).

* Major software components revision:

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 8.2
Wayland/Weston | 1.16.0/5.0.0
mesa| 18.1.9
libdrm | 2.4.85
GStreamer | 1.14.2
Kernel Ver | LTSI 4.14.75 (BSP v3.9.2)
glibc | 2.28.0
systemd | 239

* R-Car Gen3 Evaluation Software Packages for Yocto v3.15.0 and Wayland 1.16.0/Weston 5.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston5-20190212.zip](https://www.renesas.com/br/en/software/D6003111.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston5-20190212.zip](https://www.renesas.com/br/en/software/D6003112.html)

To download all layers:

```bash
repo init -b master -m thud-dev_v3.15.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```

# Yocto v3.9.0 + Yocto Project 2.5.1

Community Yocto BSP package v3.9.0 based on YP2.5.1 (Sumo).

* Major software components revision:

**Software**|**Revision**
-----|-----
Toolchain gcc-poky | 7.3
Wayland/Weston | 1.14.0/3.0.0
mesa| 17.3.8
libdrm | 2.4.85
GStreamer | 1.12.4
Kernel Ver | 4.14.35 (BSP v3.7.0)
glibc | 2.27.0
systemd | 237

* R-Car Gen3 Evaluation Software Packages for Yocto v3.9.0 and Wayland 1.14.0/Weston 3.0.0:
   * Evaluation Multimedia and Graphics library:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_for_Linux-weston3-20180806.zip](https://www.renesas.com/br/en/software/D6002661.html)
   * Evaluation related Linux drivers:  
   [R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-weston3-20180806.zip](https://www.renesas.com/br/en/software/D6002662.html)

To download all layers:

```bash
repo init -b master -m sumo-dev_v3.9.0.xml -u https://github.com/renesas-rcar/rcar-manifest.git
repo sync
```
