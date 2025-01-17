V3：

![](https://wiki.youyeetoo.com/r1/xctp/1.jpg)

V2：

![](https://wiki.youyeetoo.com/r1/1.jpg)
offical wiki：https://wiki.youyeetoo.com/en/r1

**Introduction:**

>The youyeetoo R1 is an Single Board Computer (SBC) designed by youyeetoo.com for the AIOT (AI of Things) market. 
{.is-success}

Despite its compact size, it boasts powerful features, powered by the flagship **RK3588s** octa-core 64-bit processor from Rockchip, built on an 8nm process, with a high clock speed of up to 2.4GHz. It integrates an ARM Mali-G610 MP4 GPU and features a built-in NPU (Neural Processing Unit) with 6 TOPS (Trillions of Operations Per Second) of AI computing power. It has faster speeds and lower power consumption, making it suitable for a wide range of AI application scenarios

Although the R1 SBC is only the size of a card (**100 * 69.3mm**), but it has a rich interfaces, including Gigabit Ethernet, HDMI output (supports 8K), Type-C, M.2 PCIe2.0, dual MIPI cameras and screens, 3 * USB2.0, 1 * USB3.0, 4 * UART serial port, 2 * I2C, GPIO * 7, SPI * 1, ADC * 2, CAN * 1 and other common interfaces for the AIOT(Internet of Things),it support multiple operating systems and can be applied to Edge computing, artificial intelligence, advertising machines, smart homes and other AIoT fields.

>**The most distinctive feature is that the R1 SBC is also equipped with an NFC(near-field communication) chip. You can use a mobile phone (android/IOS) to touch the motherboard to transfer data to each other, the youyeetoo team provides application example tutorials.**

![](https://wiki.youyeetoo.com/r1/%E6%8E%A5%E5%8F%A3%E5%9B%BE_%E8%83%8C%E9%9D%A2(%E8%8B%B1%E6%96%87)2.jpg)
![](https://wiki.youyeetoo.com/r1/%E5%AF%B9%E6%AF%94%E5%9B%BE.jpg)

>If there are any technical problems, please contact: support@youyeetoo.com
For customization needs, please contact: sales@youyeetoo.com 

## Specification
|Item|descriptions|
|:----------:|:-----------|
|**CPU**|Rockchip RK3588S (8nm LP process)，8-core 64-bit，4xCortex-A76 and 4xCortex-A55，Up to 2.4GHz frequency|
|**GPU**|ARM Mali-G610 MP4  “Odin” GPU <br />● Compatible with  OpenGL ES 1.1/2.0/3.1/3.2 <br />● OpenCL 1.1,1.2,2.0 <br />● Vulkan 1.1，1.2 450 GFLOPS <br />● 3D and 2D graphics engine |
|**NPU**|Built-in AI accelerator NPU with up to 6 TOPS, supports INT4/INT8/INT16 mixed operation<br />(TensorFlow/MXNet/PyTorch/Caffe RKNN support )|
|**RAM**|LPDDR4 4GB/8GB/16GB/32GB <span style="color:#ff0000">(option) </span> |
|**Storage**|● eMMC: 32G/64G/128G/256GB   <span style="color:#ff0000">(option)</span> <br />● M.2 slot(BOTTOM) M-Key  ：<br />&nbsp; @NVMe SSD(PCIe) 2280（ps:The speed is PCIe 2.0）<span style="color:#ff0000">（V2 version supports NVMe 2242 SSD solid-state） </span><br />&nbsp; @SATA3.0 SSD  m.2 2280<span style="color:#ff0000">（V2 version supports NVMe 2242 SSD solid-state） </span><br />● MicroSD (TF) Card Slot|
|**Network**|● Ethernet：RJ45 10/100/1000Mbps Ethernet <br />● Wireless: M.2(E-Key) Socket Expansion Slot <br /> 1. Wi-Fi5+BT5.0 module(RTL8822CE) default driver <br /> 2. WI-FI6+BT5.2 dual-band WiFi+BT module <br />●4G LTE： M.2(M-Key)Socket Expansion Slot<br />(default driver for  EC20/EC25  4G LTE Data) <br />(Need a 4G adapter board)|
|**VPU** <br />（video Codec）|**Video decoding:** <br />● 8K@60fps H.265/H.264/VP9/AVS2 <br /> ● 8K@30fps H.264 AVC/MVC<br />● 4K@60fps AV1 <br />● 1080P@60fps MPEG-2/-1/VC-1/VP8 <br /> **Video encoding:** <br /> ● 8K@30fps  H.265 / H.264 encoding <br />(Up to 32-channel 1080P@30fps decoding + 16-channel 1080P@30fps encoding)|
|**Display**<br />（Multi screen)|● HDMI: 1 x HDMI2.1 (8K@60Hz or 4K@120Hz) <br />● MIPI FPC：2 x MIPI-DSI (DSI0/DSI1  4K@60Hz)<br />default driver the MIPI7LCD (1024 * 600 LCD touch screen) <br />● <span style="color:#ff0000"> DP: 1 x Type C for DP1.4  (8K@30Hz)（V2 version is available, V3 version has been removed）</span>|
|**Camera**|MIPI FPC slots ：2 x MIPI CSI 4 lane (MIPI_CPHY0/MIPI_CPHY1)|
|**USB**|● USB-A ：USB 2.0 * 3  (Limit 500mA)<span style="color:#ff0000">(V2:USB2.0 * 2)</span><br /> ● USB-A ：USB 3.0 * 1  (Limit 1A)<br /><span style="color:#ff0000">(V3:By using the dip switch on the back, you can choose between DEVICE or HOST)</span> <br />● <span style="color:#ff0000">USB-C :  TypeC  * 1（USB3.1 OTG / DP1.4）（Limit 2A）(V2 version is available, V3 version has been removed)</span><br />● USB socket：USB 2.0 * 1（4 pin header: PH-4A 2.0mm ）|
|**Audio Output**|1. 3.5mm audio jack x 1  (with mic)<br />2. HDMI audio output<br />3. 4 pin headerJ368：R/L/GND/MIC  （header：SH1.25mm）<br />(The signal is parallel to the 3.5 audio jack)|
|**Audio Input**|1. 1.Microphone  x1 (On board ) <br /> 2. MIC socket：2pin header for MIC 3.3V（1.25mm SH1.25）<br /> 3. 3.MIC in 3.5mm audio jack|
|**M.2 Socket**|●M.2-1(BOTTOM) 2242 M-key：PCle Gen2.0 lane 2 <br />&nbsp;&nbsp; @support NVME SSD/SATA SSD <br />&nbsp;&nbsp; @support 4G LTE (need M.2 to MiniPCIE adapter board)<br />● M.2-2(TOP)2230 E-key：Support module（WIFI5+BT5.0 / WIFI6+BT5.2）|
|**30PIN Socket**<br />（extending）<br />header：PH2.0mm|●I2C:I2C * 3 (I2C1、I2C3、I2C7) default 3.3V <br />●UART：UART * 3(UART5、UART7、UART9) default 3.3V<br />●CAN：CAN * 1 （need CAN conversion board ）<br />●PWM：PWM * 1(PWM7)<br />●ADC: ADC * 2(ADC3、ADC4)<br />● GPIO:GPIO pin * 7    default 3.3V support 1.8V(need change BIOS)<br />(GPIO1_A7/GPIO1_A4/GPIO1_D5/GPIO2_A6/GPIO1_B1/GPIO0_B0/GPIO0_A0)<br />●VCC:VCC * 2(VCC3v3、VCC5v)<br />●SPI(pin:14,16,19,21,23) Reuses I2C7 and UART9|
|**Debug port**|Debug UART * 1 （UART2  3P  SH1.25）|
|**LED light**|LED * 2 red/green，4 Pin out socket ,parallel，（Programmable）|
|**Button**|key * 4  :Boot/Reset /Recovery /Power|
|**Power**|● DC jeck : 12V（5.5x2.1mm，12V3A） <br />● Pin socket  red: 2Pin  2.54 pitch|
|**RTC**|RTC Button battery socket ：2Pin 1.25mm  SH1.25|
|**Size**|100 x 69.3mm|
|**NFC**|NFC near field communication, Connect an external antenna, you can Data transfer with mobile phone,  android/iOS support <br />youyeetoo.com provides examples tutorials and API |
|**HDMI IN**|Maximum Support 4K@60Hz (YUV420  )  <span style="color:#ff0000"> (option) </span> <br />（Adapter board to the MIPI-CSI port：  RK628D ）|
|**OS Support**|● Android 13(kernel 5.10) <br />● Debian 11(kernel 5.10) <br /> ● Ubuntu 22.04(kernel 5.10) <br /> ● Linux Buildroot(kernel 5.10) <br />●  OpenHarmony(4.0) <br />|


