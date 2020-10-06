Table of Contents
=================

* [R-Car Gen3 Release Note](#r-car-gen3-release-note)
* [R-Car Gen3 firmware and device tree](#r-car-gen3-firmware-and-device-tree)
   * [Salvator-XS](#salvator-xs)
   * [Salvator-X](#salvator-x)
   * [Ebisu-4D](#ebisu-4d)
   * [Ebisu](#ebisu)
   * [R-Car Starter Kit premier (H3ULCB)](#r-car-starter-kit-premier-h3ulcb)
   * [R-Car Starter Kit pro (M3ULCB)](#r-car-starter-kit-pro-m3ulcb)
   * [R-Car Starter Kit pro (M3NULCB)](#r-car-starter-kit-pro-m3nulcb)

***

# R-Car Gen3 Release Note

For Community Yocto BSP, please refer to [[R-Car Gen3 Community Yocto BSP Release Note|R-Car-Gen3-Community-Yocto-BSP-Release-Note]].

# R-Car Gen3 firmware and device tree

The following tables describe firmware and device tree information of R-Car Gen3 boards.

**Note:**

Since Yocto Project 2.6, the `Image-` prefix was removed from the device tree name.

## Salvator-XS

| SoC | DDR | U-Boot/IPL |Device tree|
| ------ | ------ | ------ | ------ |
| H3 | 8GB (2GB x 4ch) | bl2-salvator-x-4x2g.srec <br> bl31-salvator-x-4x2g.srec <br> bootparam_sa0-4x2g.srec <br> cert_header_sa6-4x2g.srec <br> tee-salvator-x.srec <br> u-boot-elf-salvator-xs-4x2g.srec | Image-r8a7795-salvator-xs-4x2g.dtb |
| H3 | 4GB (1GB x 4ch) | bl2-salvator-x.srec <br> bl31-salvator-x.srec <br> bootparam_sa0.srec <br> cert_header_sa6.srec <br> tee-salvator-x.srec <br> u-boot-elf-salvator-xs.srec | Image-r8a7795-salvator-xs.dtb |
| M3 | 8GB (4GB x 2ch) | bl2-salvator-x.srec <br> bl31-salvator-x.srec <br> bootparam_sa0.srec <br> cert_header_sa6.srec <br> tee-salvator-x.srec <br>u-boot-elf-salvator-xs-2x4g.srec | Image-r8a7796-salvator-xs-2x4g.dtb |
| M3 | 4GB | bl2-salvator-x.srec <br> bl31-salvator-x.srec <br> bootparam_sa0.srec <br> cert_header_sa6.srec <br> tee-salvator-x.srec <br> u-boot-elf-salvator-xs.srec | Image-r8a7796-salvator-xs.dtb |
|M3N | 2GB | bl2-salvator-x.srec <br> bl31-salvator-x.srec <br> bootparam_sa0.srec <br> cert_header_sa6.srec <br> tee-salvator-x.srec <br> u-boot-elf-salvator-xs.srec | Image-r8a77965-salvator-xs.dtb |

## Salvator-X

| SoC | DDR | U-Boot/IPL |Device tree|
| ------ | ------ | ------ | ------ |
| H3 | 4GB (1GB x 4ch) | bl2-salvator-x.srec <br> bl31-salvator-x.srec <br> bootparam_sa0.srec <br> cert_header_sa6.srec <br> tee-salvator-x.srec <br> u-boot-elf-salvator-x.srec | Image-r8a7795-salvator-x.dtb |
| M3 | 4GB | bl2-salvator-x.srec <br> bl31-salvator-x.srec <br> bootparam_sa0.srec <br> cert_header_sa6.srec <br> tee-salvator-x.srec <br> u-boot-elf-salvator-x.srec | Image-r8a7796-salvator-x.dtb |
| M3N | 2GB | bl2-salvator-x.srec <br> bl31-salvator-x.srec <br> bootparam_sa0.srec <br> cert_header_sa6.srec <br> tee-salvator-x.srec <br> u-boot-elf-salvator-x.srec | Image-r8a77965-salvator-x.dtb |

## Ebisu-4D

| SoC | DDR | U-Boot/IPL |Device tree|
| ------ | ------ | ------ | ------ |
| E3 | 2GB | bl2-ebisu-4d.srec <br> bl31-ebisu-4d.srec <br> bootparam_sa0-4d.srec <br> cert_header_sa6-4d.srec <br> tee-ebisu.srec <br> u-boot-elf-ebisu-4d.srec | Image-r8a77990-ebisu-4d.dtb (R-Car E3 Ver.1.1) <br> Image-r8a77990-es10-ebisu-4d.dtb (R-Car E3 Ver.1.0) |

## Ebisu

| SoC | DDR | U-Boot/IPL |Device tree|
| ------ | ------ | ------ | ------ |
| E3 | 1GB | bl2-ebisu.srec <br> bl31-ebisu.srec <br> bootparam_sa0.srec <br> cert_header_sa6.srec <br> tee-ebisu.srec <br> u-boot-elf-ebisu.srec | Image-r8a77990-ebisu.dtb (R-Car E3 Ver.1.1) <br> Image-r8a77990-es10-ebisu.dtb (R-Car E3 Ver.1.0) |

## R-Car Starter Kit premier (H3ULCB)

| SoC | DDR | U-Boot/IPL |Device tree|
| ------ | ------ | ------ | ------ |
| H3 | 8GB | bootparam_sa0-4x2g.srec <br> bl2-h3ulcb-4x2g.srec <br> cert_header_sa6-4x2g.srec <br> bl31-h3ulcb-4x2g.srec <br> tee-h3ulcb.srec <br> u-boot-elf-h3ulcb-4x2g.srec | Image-r8a7795-h3ulcb-4x2g.dtb |
| H3 | 4GB | bootparam_sa0.srec <br> bl2-h3ulcb.srec <br> cert_header_sa6.srec <br> bl31-h3ulcb.srec <br> tee-h3ulcb.srec <br> u-boot-elf.srec (Yocto v2.23, v3.4, v3.6, v3.7 and v3.9) <br> u-boot-elf-h3ulcb.srec (Yocto v3.13 or later) | Image-r8a7795-h3ulcb.dtb |

## R-Car Starter Kit pro (M3ULCB)

| SoC | DDR | U-Boot/IPL |Device tree|
| ------ | ------ | ------ | ------ |
| M3 | 8GB | bootparam_sa0.srec <br> bl2-m3ulcb.srec <br> cert_header_sa6.srec <br> bl31-m3ulcb.srec <br> tee-m3ulcb.srec <br> u-boot-elf-m3ulcb-2x4g.srec | Image-r8a7796-m3ulcb-2x4g.dtb |
| M3 | 2GB | bootparam_sa0.srec <br> bl2-m3ulcb.srec <br> cert_header_sa6.srec <br> bl31-m3ulcb.srec <br> tee-m3ulcb.srec <br> u-boot-elf.srec | Image-r8a7796-m3ulcb.dtb |

## R-Car Starter Kit pro (M3NULCB)

| SoC | DDR | U-Boot/IPL |Device tree|
| ------ | ------ | ------ | ------ |
| M3N | 2GB | bootparam_sa0.srec <br> bl2-m3nulcb.srec <br> cert_header_sa6.srec <br> bl31-m3nulcb.srec <br> tee-m3nulcb.srec <br> u-boot-elf.srec | Image-r8a77965-m3nulcb.dtb |