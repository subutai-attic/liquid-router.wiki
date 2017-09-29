The Subutai™ Router Project is an open hardware project sponsored by [Optimal Dynamics](https://optimal-dynamics.com/liquid-router.html). 

![](https://optimal-dynamics.com/img/content/1.jpg)

![](https://optimal-dynamics.com/img/content/2.jpg)

The Subutai™ Router is an Artix 7 50T based device composed of a Layer 2 controlled 5 port Ethernet Switch interface, a 802.11n Wi-fi + Bluetooth 4.0 interface and has 12 eMMC 5.0 device interfaces.

![](https://i.imgsafe.org/11e032c8b6.png)

As a daughter board, it extends the [Parallella](https://www.parallella.org/) open hardware product. A Parallella board attaches to the Subutai™ Router through 4 backside samtech connectors. The Subutai™ Router effectively turns the Parallella product we all love into an experimentation platform for prototyping cloud routers and IoT gateways. It also removes storage bottlenecks due to the limitations of USB 2 on the Parallella.  

![](https://i.imgsafe.org/11e0447445.png)
The Parallella doesn't have a JTAG interface but we added one to the LR. The Parallella JTAG port which is a P5 connector on LR can be used to program the Parallella. The P17 connector of LR is for the JTAG interface of Artix 7 50T of the Subutai™ Router.

![](https://i.imgsafe.org/11e0573f1d.png)
The board is intended to compliment the [Subutai Social Platform](https://subutai.io/). More information about Subutai Social and how it works with the Subutai™ Router can be found [here](https://optimal-dynamics.com/how-it-works-together.html).

Besides enhancing the Parallella's capabilities with a radio, and switch interfaces, the Subutai™ Router can act as a network HSM. The high speed storage of the Subutai™ Router is also designed for real-time sensor fusion applications in industry. Meanwhile it is also a hardware accelerated Subutai Social appliance designed to connect the Internet of Things to the P2P cloud.   

The board's Parallella connectivity is based on a high speed LVDS bus architecture between the PL side of Parallella Zynq and the Artix 7 50T of Subutai™ Router. The LVDS communication scheme enables ip core designers to host cores on the Artix7 50T fabric while accessing them from the operating system (Linux) running on the Parallella. The ip core's for the LVDS design can be accessed from the [FPGA repository of Subutai Social](https://github.com/subutai-io/pars/tree/master/FPGA/F2F_comm).

The eMMC 5.0 devices used with the Subutai™ Router are available [here](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G135393548479) from HardKernel. 

The eMMC 5.0 host controller ip core designs are available as an [open source project](https://github.com/subutai-io/pars/tree/master/FPGA/eMMC_HC_v1.0) too.

The team has tested these ip cores with the devices and measured a read speed of around 60 MB/s per eMMC module. Using Linux SW RAID, a stripped configuration exhibited 100MB/s with 2 emmc devices. The team is also working on a hardware RAID controller ip core [here](https://github.com/subutai-io/pars/tree/master/FPGA/eMMC_RAID0_Controller).

With a TPM added to the board, secure boot will be enabled to host a network HSM on the device. Additional security functions will be implemented in Artix 7 50T to make it serve as a security device for the LAN in the near future.

One can use the Artix FPGA to make a real-time hardware accelerated data fusion application for sensors. The WIFI and BT 4.0 interfaces allow the Subutai™ Router to connect to sensors. Additionally each eMMC interface can also serve as a peripheral bus interconnect: like CAN bus to connect the router directly via buses to devices. This is great for automotive and industrial sector use cases. Its high speed storage helps acquire while analyzing the data at faster than line rate speeds. 

The power of Parallella with the LR's fluidity to adapt to any IoT architecture make us very pleased to introduce it to the technology enthusiast community and industrial developers at large. We will keep making more announcement regularly to update the community on our progress.

Sunshine,

Subutai Hardware Community
