The Liquid Router Project is handled by [Optimal Dynamics](https://optimal-dynamics.com/liquid-router.html) Hardware Team. 

![](https://optimal-dynamics.com/img/content/1.jpg)

![](https://optimal-dynamics.com/img/content/2.jpg)

The Liquid Router is an Artix 7 50T based device which has Layer 2 controlled 5 port Ethernet Switch interface, a 802.11n Wi-fi + Bluetooth 4.0 interface and has 12 eMMC 5.0 devices interfaces.

![](https://i.imgsafe.org/11e032c8b6.png)

It can also be stacked up with the powerful open hardware project product [Parallella](https://www.parallella.org/) with its 4 backside connectors. 

![](https://i.imgsafe.org/11e0447445.png)
The Parallella doesn't have a JTAG interface as default and one can use LR's Parallella JTAG port which is P5 connector of LR. The P17 connector of LR is for the JTAG interface of Artix 7 50T of Liquid Router.

![](https://i.imgsafe.org/11e0573f1d.png)
The board is intended to be used with the [Subutai Social Platform](https://subutai.io/) which is explained [here](https://optimal-dynamics.com/how-it-works-together.html).

This device doesn't only enhances the capabilities of the Parallella board with the addition of radio, switch and the storage interfaces, but also it can be used as a cryptographic storage and transaction applications as a hardware accelerator.

The board's usage with the Parallella will be based on a high speed LVDS bus architecture between the PL side of Parallella Zynq and the Artix 7 50T of LR. The LVDS communication scheme makes the user be able to implement any ip core on the Artix7 50T and access them from Linux of Parallella. The LVDS ip cores' design can be accessed from the [FPGA repo of Subutai Social](https://github.com/subutai-io/pars/tree/master/FPGA/F2F_comm).

The emmc 5.0 devices to be used wtih the LR are the ones [here](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G135393548479). 

The Digital Design Team of optimal-dynamics.com has designed the emmc 5.0 host controller ip core in an [open source project](https://github.com/subutai-io/pars/tree/master/FPGA/eMMC_HC_v1.0) :)

The Team has tested these ip cores with the devices and measured a read speed of around 60 MB/s. Then they have used Linux SW raid and accessed a bandwidth of 100MB/s with 2 emmc devices. Team are also nowadays working on a hardware raid controller ip core [here](https://github.com/subutai-io/pars/tree/master/FPGA/eMMC_RAID0_Controller).

With some TPMs added to the board, it will have a secure boot mechanism, additionally some security functions will be implemented in Artix 7 50T to make this engine a hardware security module in near future.

With the onboard 5 port Ethernet Switch, one can use the Artix FPGA to make a hardware accelerated data analytics application in real time.

The WIFI and BT 4.0 interface allows the user to easily adopt the system to an iot platform in a hardware accelerated sensor analytics application.

The power of Parallella with the fluid dynamics and easy to adopt/security oriented architecture of Liquid Router will make us pleased to show our application videos and outputs to all technology enthusiasts in our blog which we will anounce very shortly.

Sunshine,

Optimal Dynamics Hardware Team
