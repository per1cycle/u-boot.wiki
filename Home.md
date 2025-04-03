# Upstream status:
1. [bpi-f3](#bpif3)
2. [lpi3a](#lpi3a)

## Status for bpi-f3 <a name="bpif3"></a>

Status
| Component | Related works | Test Result | Note |
| :---------| :----------- | :-----------| :----|
| Minimal System | uboot shell/ddr/defconfig/base dt/uart/board | Accept | https://lore.kernel.org/u-boot/20241215-pickup-bpif3-v8-2-c78b96b9927b@gmail.com/ |
| Clock | clk | Works | https://github.com/per1cycle/u-boot/tree/mmc |
| Pinctrl | pinctrl | TODO |  |
| Reset | reset | Accept| https://github.com/per1cycle/u-boot/commits/b4/k1-reset/ |
| Ram | ddr | Works | https://lore.kernel.org/u-boot/20250120-get-dram-size-v5-1-2ad4f2e7a270@per1cycle.org/ |
| emmc | emmc | On working | https://github.com/per1cycle/u-boot/tree/mmc |
| Second program loader | spl | TODO |  |
| Network | ethernet | TODO |  |
| PCIe |  | TODO |  |
| USB |  | TODO |  |


## Status for lpi3a <a name="lpi3a"></a>

Status
| Component | Related works | Test Result | Note |
| :---------| :----------- | :-----------| :----|
| Minimal System | uboot shell/ddr/defconfig/base dt/uart/board | Internal |  |
| Clock | clk | TODO |  |
| Pinctrl | pinctrl | TODO |  |
| Reset | reset | TODO |  |
| Ram | ddr | TODO |  |
| Second program loader | spl | TODO |  |
| Network | ethernet | TODO |  |
| PCIe |  | TODO |  |
| USB |  | TODO |  |
