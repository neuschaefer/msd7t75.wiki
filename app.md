The last boot stage in vendor firmware is the application image, an eCos that's
a whopping 18 MiB in size (uncompressed). It contains all the drivers and
firmware blobs that one could ever want, as well as the actual TV viewing
application. Notably absent: any kind of privilege separation. The whole thing
still runs in kernel mode.


<details>
<summary>Boot log</summary>

```
MI_HWCAPS_Init: Module has been initialized!
Flash is detected (0x0504, 0xC2, 0x20, 0x18)[STBData][31]m_unSNStartAddr=0x140000,m_unHDCPStartAddr=0x140020,m_unMACStartAddr=0x140228, m_unPVRFlagAddr=0x1402e8, m_unCustomerCodeAddr=0x140308
MDrv_SERFLASH_GetInfo()
        u32AccessWidth = 1
        u32TotalSize   = 16777216
        u32SecNum      = 256
        u32SecSize     = 65536
[ReadHDCPKey][185]unHDCPActLen=512,unHDCPLen=512
[ReadHDCPKey][195]dwHDCPCRC=0xf257c4c1,dwHDCPOrgCRC=0xf257c4c1
[ReadHDCPKey][206]en_Err=0
[AppSetHDCPKey:137]====0x93
[AppSetHDCPKey:147]====0
MDrv_IIC_Init  PORT  1
MDrv_IIC_InitPort0: OK
UTOPIA ASSERT: 0, /users/singo.chang/swork/PERFORCE/THEALE/utopia_release/UTPA2-212.0.x_Keres_Series/build/../mxlib/hal/kirin/gpio/halGPIO.c HAL_Gpio_Set_High 1027
=========================================================================================
[FrontEnd_Index 0]  Demod: DEMOD_MSB124X       Tuner: TUNER_MXL608    I2C_Port:I2C0
=========================================================================================
MDrv_IIC_Init  PORT  1
MDrv_IIC_InitPort0: OK
MDrv_IIC_Init  PORT  1
MDrv_IIC_InitPort0: OK

 MDrv_Dish_Init failed-1-ReadBytes fail!
 MDrv_Dish_Init failed-2-WriteBytes fail!MDrv_DMD_MSB124X_Init Init DVBC DSP Table By Device Driver ...
MDrv_DMD_MSB124X_Init Init DVBT DSP Table By Device Driver ...
MDrv_DMD_MSB124X_Init Init DVBT2 DSP Table By Device Driver ...
MSPI Driver Already init
MDrv_DMD_MSB124x_Init Init MDrv_DMD_SSPI_Init Fail
@MSB124X, MIU self test successful.
[msb124x][beg]LoadDspCodeToSDRAM_dvbs2
dvbt dsp reg init ok
============[MDrv_TSP_Exit] TSP Exit Start ==============
============[MDrv_TSP_Exit] TSP Exit End ============

[utopia info] close module id: MODULE_DMX
************************ Start TSP_Init ************************
 <FWTSP> : Reset TSP CPU Success.
>> FwVersion:00412300 , Date:20130725
************************* End TSP_Init *************************
Go through DSCMB
[MWPVR] Not Initialize PVR!
[MDrv_SC_SetBuffAddr][5674] not support
[MDrv_SC_SetBuffAddr][5674] not support
[[utopia]]      Start HAL_AUDIO_AllocateVars InitShmFlag=0
[[utopia]]      create Audio SHM data ...
[[utopia]]      Audio SHM data is created
[[utopia]]      reset Audio SHM data ...
[[utopia]]      End HAL_AUDIO_AllocateVars InitShmFlag=1, ClientCounter=1
[[utopia]]      Audio TEE Info SHM is created...
[[utopia]]      reset Audio TEE Info SHM data ...
[[utopia]]      In HAL_AUDIO_SetDspBaseAddr, line(4803), u8Index(0x2), u32Bin_Base_Address(0x0), u32Mad_Base_Buffer_Adr(0xcb03000)
[[utopia]]      2 DSPBinBaseAddress = 0x0
[[utopia]]      2 DSPMadBaseBufferAdr = 0xcb03000
[[utopia]]      2 DSPMadMIUBank = 0
[[utopia]]      Start HAL_AUDIO_AllocateVars InitShmFlag=1
[[utopia]]      HAL_AUDIO_AllocateVars QUERY ClientCounter=1
[[utopia]]      End HAL_AUDIO_AllocateVars InitShmFlag=1, ClientCounter=1
[[utopia]]      MDrv_AUDIO_PCM_Init: Init PCM device
      HAL_MAD2_SetMemInfo : SE_DSP_DDR_ADDR = 0x0CD03000, DEC_R2_ADDR = 0x0CB03000
       ======> Audio DEC_R2 Base : cb03000
MDrv_AUDIO_SeSystemLoadCode()
audio DSP_SE LoadCode success..
MDrv_AUDIO_DecoderLoadCode()
DSP1 LoadCode success..
DEC System code download finished!
[[utopia]]      ===== Check Audio Decoder Protection from hash-key IP =====
[[utopia]]      Hash-key Support DD.
[[utopia]]      Hash-key Support DD+.
[[utopia]]      Hash Key Check Dolby MS11 Fail, no Dolby MS11 license!!
[[utopia]]      Hash Key Check Dolby MS12 LC profile Fail, no Dolby MS12 LC profile license!!
[[utopia]]      Hash Key Check Dolby MS12 D profile Fail, no Dolby MS12 C profile license!!
[[utopia]]      Hash Key Check Dolby MS12 B profile Fail, no Dolby MS12 B profile license!!
[[utopia]]      Hash Key Check Dolby Pulse(MS10_DDT) Fail, no Dolby Pulse(MS10_DDT) license!!
[[utopia]]      Hash-key Support Generic HE-AAC!!
[[utopia]]      Hash Key Check DDCO Fail, no DDCO license!!
[[utopia]]      Hash Key Check DTS Fail, no DTS license!!
[[utopia]]      Hash Key Check WMA Fail, no WMA license!!
[[utopia]]      Hash-key Support DRA.
[[utopia]]      Hash Key Check DTSLBR Fail, no DTSLBR license!!
[[utopia]]      Hash Key Check DTSE Fail, no DTSE license!!
[[utopia]]      Hash Key Check DTSNeoUltra Fail, no DTSNeoUltra license!!
[[utopia]]      Hash Key Check SRS_TSHD Fail, no SRS_TSHD license!!
[[utopia]]      Hash Key Check SRS_THEATERSOUND Fail, no SRS_THEATERSOUND license!!
[[utopia]]      Hash Key Check DTS_StudioSound3D Fail, no DTS_StudioSound3D license!!
[[utopia]]      Hash Key Check COOK Fail, no COOK license!!
[[utopia]]      Hash Key Check DTS_HD Fail, no DTS_HD license!!
[[utopia]]      Hash Key Check Dolby volume Fail, no Dolby volume license!!
[[utopia]]      Hash Key Check SRS_PURESND Fail, no SRS_PURESND license!!
[[utopia]]      ===== Check Protection IP End                         =====
[[utopia]]
 ==========Audio R2 & DSP Version Check==================[[utopia]]
          DEC-R2:0x00DF61     DSP System:0x000B52
Audio R2 codec is same(0x3), no need to reload
<<<_MI_DISP_GetHandle[5905] Invalid Video Window hHandler !
MI_DISP_GetHandle[1934]: Error 0x7: failed to _MI_DISP_GetHandle(...)!
MI_AUDIO_Init[2732]: Open Disp handle failed!!

============== Dump Data ==============

ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
============== Dump End ==============
_MI_SPI_LoadEnv[458]: Read Env First Block Error, Read mirror block now ...

============== Dump Data ==============

ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
============== Dump End ==============
_MI_SPI_LoadEnv[464]: Read mirror block Fail !!! Check if the env is stored in serial flash!!
MI_FLASH_LoadEnv[1553]: Load env fail
MDrv_PNL_Init u32PnlRiuBaseAddr = bf200000
MDrv_PNL_Init u32PMRiuBaseAddr = bf000000
[_MDrv_PNL_Init_LPLL][323]pstPanelInitData->u16Width=1280, pstPanelInitData->u16Height=720
[_MDrv_PNL_Init_LPLL][325]u16HTotal=1980,u16VTotal=750,pstPanelInitData->u16HTotal=1980,pstPanelInitData->u16VTotal=750, u16DefaultVFreq=500
[_MDrv_PNL_Init_Output_Dclk][369]pstPanelInitData->u16Width=1280, pstPanelInitData->u16Height=720
[_MDrv_PNL_Init_Output_Dclk][371]u16HTotal=1980,u16VTotal=750,pstPanelInitData->u16HTotal=1980,pstPanelInitData->u16VTotal=750, u16DefaultVFreq=500
[XC,Version] 00709801
 no need to patch

[CPU INFO] cpu openCPUIoctl - MDrv_CMD_CPU_QueryClock

[utopia info] close module id: MODULE_CPU
DAC eTiming =4
DAC Panel Table Index =4
DAC eTiming =4
HDMITx eTiming =5
[VE info] VE open
[Hal_VE_EnableDI][1659] bEnable = 0, bIsDNR2VE = 0
[Fail][MDrv_MVOP_GetStatus,2600]
>>>MI_TTX_Init[698]
_eTtxStatus 0
stOsdCaps.stGopCfg.u8Subtitle = 0x2
<<<MI_TTX_Init[703]
>>>MI_TTX_Open[717]
_eTtxStatus 1
apiTTX_AllocTTPktBuffer
TT_WriteCommand(TTX_CMD_INIT_TTX, 0, 0)
<<<MI_TTX_Open[726]
>>>MI_TTX_SetAttr[741]
_eTtxStatus 2
Set TT_MODE_Normal mode
<<<MI_TTX_SetAttr[762]
>>>MI_TTX_SetAttr[741]
_eTtxStatus 2
<<<MI_TTX_SetAttr[756]
>>>MI_TTX_SetAttr[741]
_eTtxStatus 2
<<<MI_TTX_SetAttr[750]

[GOP INFO] gop open
Swayer s32CustomerPoolID=1985216515
Set to Mixer
Set to Mixer
Usb init
[NCM]The allocted address is 0xa6d31cf0
Init Software Timer ok
Init USB MSC
[USB] MS USB Host Lib for KIRIN only
Init chip KIRIN, port 0
[USB] constant upll NLib usb_init start, UTMI base 0xbf207500, USBC base 0xbf200e00, UHC base 0xbf204800, USBBC base 0xbf226e00
ehci_hcd (CPE_AMBA) at 0x0xbf204800, irq 7
new USB Bus, assigned pBus number 1
pQh: 0xa6d32000, pQh->qh_dma_addr: 0x06d32000
Allocate a non-cacheable memory pool for periodic frame list array 0xa6d34000, size 1024
qh dma addr: 0x06d32000
[EHCI] Enable Park Mode: 3
EHCI 1.00, driver eCos Newhost
[root hub] device address 1
USB device manufacturer string (index 3) = MStar eCos 1.0 ehci_hcd
USB device product string (index 2) = CPE_AMBA EHCI
USB device serial number string (index 1) = cpe_ehci
usbdev 1-0 - registering interface 1-0:0
USB hub found
1 port detected
ms_ehci_hcd_cpe_ehci_drv_probe_EX -> allocate usb_hcd

Usb start EX..., pRootHub = 81121b90

Init chip KIRUTask EX>> ... port 0 starting
IN, port 1
[USB] constant upll NLib usb_init start, UTMI base 0xbf207400, USBC base 0xbf200f00, UHC base 0xbf201a00, USBBC base 0xbf226e80
ehci_hcd (CPE_AMBA) at 0x0xbf201a00, irq 94
new USB Bus, assigned pBus number 2
pQh: 0xa6d36000, pQh->qh_dma_addr: 0x06d36000
Allocate a non-cacheable memory pool for periodic frame list array 0xa6d38000, size 1024
qh dma addr: 0x06d36000
[EHCI] Enable Park Mode: 3
EHCI 1.00, driver eCos Newhost
[root hub] device address 1
USB device manufacturer string (index 3) = MStar eCos 1.0 ehci_hcd
USB device product string (index 2) = CPE_AMBA EHCI 1
USB device serial number string (index 1) = cpe_ehci_1
usbdev 2-0 - registering interface 2-0:0
USB hub found
1 port detected
ms_ehci_hcd_cpe_ehci_drv_probe_EX -> allocate usb_hcd

Usb start EX..., pRootHub = 811218d0

1UTask EX>> ... port 1 starting
881 MDrv_EMAC_Init 10:00:52 Nov  8 2016
emac addr:a146739c,a0000000,1468000,1488000
Default eth0 interface Configure......
Configing IP:0.0.0.0
Configing SubNet:255.255.255.0
Configing Gateway:192.168.0.2
2224 EMAC_stop_DrvEMAC_Task0

drvEMC:Can't get MAC from EMAC reg
ister!!!
drvEMC:Plz Setting MAC Address on MBOOT FIRST!!!
(setenv ethaddr XX:XX:XX:XX:XX:XX;saveenv)
IP = 00000000
Subnet = 00ffffff
Gateway = 00000006
M0855 EMAC_PhyAddrScan phy [0]=78c9
AC = 00:30:1b:ba:02:db
Routing tables
Destination     Gateway           Mask            Flags    Interface Genmask
0.0.0.0         0.0.0.0         255.255.255.0   U        eth0
0.0.0.0         192.168.0.2     0.0.0.0         UG       eth0
127.0.0.0       127.0.0.1       255.0.0.0       UG       lo0
127.0.0.1       127.0.0.1                       U        lo0
Interface statistics
eth0    IP: 0.0.0.0, Broadcast: 0.0.0.255, Netmask: 255.255.255.0
        UP BROADCAST RUNNING MULTICAST MTU: 1500, Metric: 0
        Rx - Packets: 0, Bytes: 0, Tx - Packets: 0, Bytes: 0
lo0     IP: 127.0.0.1, Broadcast: 127.0.0.1, Netmask: 255.0.0.0
        UP LOOPBACK RUNNING MULTICAST MTU: 16384, Metric: 0
        Rx - Packets: 0, Bytes: 0, Tx - Packets: 0, Bytes: 0
Default MI_NET interface Done......
0879 EMAC_CableConnection Link change 78c9
[LzmaDecompress 1226]LzmaDecode:  nRet:0
[LzmaDecompress 1226]LzmaDecode:  nRet:0
 APAssert: "nFlashBlockCount < 3", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/Archive/FlashFSRW/InitFlashBlockList.cpp, at line 63
ThisUVE.initedEMAC  = 1
EMAC: init done
 APAssert: "nFlashBlockCount < 3", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/Archive/FlashFSRW/InitFlashBlockList.cpp, at line 63
 APAssert: "nFlashBlockCount < 3", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/Archive/FlashFSRW/InitFlashBlockList.cpp, at line 63
 APAssert: "nFlashBlockCount < 3", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/Archive/FlashFSRW/InitFlashBlockList.cpp, at line 63
 APAssert: "nFlashBlockCount < 3", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/Archive/FlashFSRW/InitFlashBlockList.cpp, at line 63
 APAssert: "nFlashBlockCount < 3", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/Archive/FlashFSRW/InitFlashBlockList.cpp, at line 63
 APAssert: "nFlashBlockCount < 3", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/Archive/FlashFSRW/InitFlashBlockList.cpp, at line 63
 APAssert: "nFlashBlockCount < 3", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/Archive/FlashFSRW/InitFlashBlockList.cpp, at line 63
 APAssert: "unRe == 1", in file /home/liaoyuansong/MAS1110/DTV/Component/ServicesDataBasePlayer/DataBase/DataBase.cpp, at line 3761
 APAssert: "pEventStrategyNotify != NULL", in file /home/liaoyuansong/MAS1110/DTV/Services/CombinationServices/UpdateLiveEventInfo/EventStrategy/EventStrategy.cpp, at line 14
[LockingNotify][229]---0/0/0
m_ucStandby = 0
m_ucMute = 0
m_ucMainVolume = 22
m_ucEnableAD = 0
m_ucADVolume = 21
m_ucPreferenceAudioFormat = 0
m_ucPreferenceAudioType = 128
m_ucDigitalOutput = 0
m_ucAudioChannel = 0
m_ucSDResolution = 4
m_ucHDResolution = 19
m_ucHDMICECEnable = 1
m_ucAspectRatio = 2
m_ucMatchMode = 0
m_ucAutoTimeZoneEnable = 1
m_ucSummerTime = 0
m_ucManualTimeZone = 27
m_acContryCode = DEU
m_ucRegionId = 0
m_acFirstAudioLanguageCode = deu
m_acSecondAudioLanguageCode = eng
m_ucSubtitleEnable = 0
m_acFirstSubtitleLanguageCode = ger
m_acFirstSubtitleLanguageCode = gng
m_ucPGLevel = 15, m_ucPGControlOff = 0
m_ucGroupIndex = 0
m_usServiceIndex = 0
m_sLongtitude = 0
m_sLatitude = 0
m_ucOSDTransparency = 100
m_ucScreenBrightness = 50
m_ucScreenContrast = 50
m_ucScreenSaturation = 50
m_ucIndividualVolumeOnOff = 0
m_ucIndividualAudioChannelOnOff = 0
m_ucIndividualAudioLanguageOnOff = 0
m_ucIndividualSubtitleLanguageOnOff = 0
m_usLastTVServiceIndex = 0
m_usLastRadioServiceIndex = 0
m_ucVBITeletextOutput = 0
m_ucVBICCOutput = 0
[_MDrv_PNL_Init_LPLL][323]pstPanelInitData->u16Width=1920, pstPanelInitData->u16Height=1080
[_MDrv_PNL_Init_LPLL][325]u16HTotal=2640,u16VTotal=1125,pstPanelInitData->u16HTotal=2640,pstPanelInitData->u16VTotal=1125, u16DefaultVFreq=500
[_MDrv_PNL_Init_Output_Dclk][369]pstPanelInitData->u16Width=1920, pstPanelInitData->u16Height=1080
[_MDrv_PNL_Init_Output_Dclk][371]u16HTotal=2640,u16VTotal=1125,pstPanelInitData->u16HTotal=2640,pstPanelInitData->u16VTotal=1125, u16DefaultVFreq=500
DAC eTiming =6
DAC Panel Table Index =6
DAC eTiming =6
[LockingNotify][229]---0/0/0
HDMITx eTiming =7
[Hal_VE_EnableDI][1659] bEnable = 0, bIsDNR2VE = 0
[LockingNotify][229]---0/0/0
[_MDrv_PNL_Init_LPLL][323]pstPanelInitData->u16Width=1280, pstPanelInitData->u16Height=720
[_MDrv_PNL_Init_LPLL][325]u16HTotal=1980,u16VTotal=750,pstPanelInitData->u16HTotal=1980,pstPanelInitData->u16VTotal=750, u16DefaultVFreq=500
[_MDrv_PNL_Init_Output_Dclk][369]pstPanelInitData->u16Width=1280, pstPanelInitData->u16Height=720
[_MDrv_PNL_Init_Output_Dclk][371]u16HTotal=1980,u16VTotal=750,pstPanelInitData->u16HTotal=1980,pstPanelInitData->u16VTotal=750, u16DefaultVFreq=500
DAC eTiming =4
DAC Panel Table Index =4
DAC eTiming =4
[LockingNotify][229]---0/0/0
HDMITx eTiming =5
[Hal_VE_EnableDI][1659] bEnable = 0, bIsDNR2VE = 0
[LockingNotify][229]---0/0/0
<<<_MI_DISP_CalHDWin[3346] MDrv_MVOP_GetOutputTiming failed!!
<<<MI_DISP_ApplySetting[3867] fatal error, return
<<<ADIVIDEOSetMatchMethod[721] MI_DISP_ApplySetting error
>>>MI_PM_GetAttr[1603]
<<<MI_PM_GetAttr[1629]
[LockingNotify][229]---0/0/0
[ADIBLVirEEPROMRegister 269]ii:0 index:2, flashAddr:0x120000 ok!
[BBCB_GetBBCB 99]result:0x0
[LoaderCoreAPI_InitApplicationModule 19]LC_ReadLoaderPartition result:0
[ReadMAC][270]unMACActLen=12,unMACLen=64
[ReadMAC][280]dwMACCRC=0x3a186ffd,dwMACOrgCRC=0x3a186ffd
[ReadMAC][290]MAC=8C6D5055DF4B\n[ReadMAC][293]en_Err=0
2224 EMAC_stop
 8c  6d  50  55  df  4b Mac addr 8c:6d:50:55:df:4b
IP = 00000000
Subnet = 00ffffff
Gateway = 00000006
MAC = 8c:6d:50:55:df:4b
Routing tables
Destination     Gateway           Mask            Flags    Interface Genmask
0.0.0.0         0.0.0.0         255.255.255.0   U        eth0
127.0.0.0       127.0.0.1       255.0.0.0       UG       lo0
127.0.0.1       127.0.0.1                       U        lo0
Interface statistics
eth0    IP: 0.0.0.0, Broadcast: 0.0.0.255, Netmask: 255.255.255.0
        UP BROADCAST RUNNING MULTICAST MTU: 1500, Metric: 0
        Rx - Packets: 0, Bytes: 0, Tx - Packets: 0, Bytes: 0
lo0     IP: 127.0.0.1, Broadcast: 127.0.0.1, Netmask: 255.0.0.0
        UP LOOPBACK RUNNING MULTICAST MTU: 16384, Metric: 0
        Rx - Packets: 0, Bytes: 0, Tx - Packets: 0, Bytes: 0
[ReadPEF][340]en_Err=0
[CAInit:203]============eEN_STB_DATA = 0,unPEFActLen = 60
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[BBCB_GetBBCB 99]result:0x0
[BBCB_GetBBCB 99]result:0x0
[BBCB_GetBBCB 99]result:0x0
Call MI_CIPHER_Open success(eCaVid = 4)
[LoaderCoreSPI_Device_GetChecksum 140]--MAC(len:18,rtn:0): 298c1afd 98194e12 75cd7a28 fbf6dc9c tick:11954<<<<
[LC_VerifyMACSignature 562]---OK---
Call MI_CIPHER_Open success(eCaVid = 4)
[LoaderCoreSPI_Device_GetChecksum 140]--MAC(len:132,rtn:0): 74a1e3a3 2364083a ea233c7d b6ced0a6 tick:12026<<<<
[LC_VerifyMACSignature 562]---OK---
[BBCB_GetBBCB 99]result:0x0
[BBCB_GetBBCB 99]result:0x0

[ADI_CA_Initialize 231] UniversalClient_StartCaClient: nRet 0
SET gusDeviceSubCustomer: 0xa3
[BBCB_GetBBCB 99]result:0x0
[BBCB_GetBBCB 99]result:0x0
[BBCB_GetBBCB 99]result:0x0
[IRDETOOTAInitialise 98] init nResult:0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0

[CloakMsgNortify 59]sCoreStatus.m_aucCoreList: (I01) D500-0   M05 m00 N00 C01 S00 V09 T00

[CloakMsgNortify 61]sCoreStatus.m_aucCoreUpdateStutus:

[CloakMsgNortify 73] UC_GLOBAL_NOTIFY_FLEXIFLASH_MESSAGE (I01) D500-0   M05 m00 N00 C01 S00 V09 T00   5.0.0-1.0

5.0.0-1.0 (I01) D500-0   M05 m00 N00 C01 S00 V09 T00
[Warning] Bad mac_config_data.macrovisionConfig.length: 17
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
===ChangeInitLogoToDyon, 697, unCRC = 0xd474139e ====
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
===ChangeInitLogoToDyon, 704, unCRC = 0x1e5ea41e ====
[LockingNotify][229]---0/0/0
===ChangeInitLogoToDyon, 711, unCRC = 0x30ccc978 ====
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[CurlInit:210]========================m_unIsCreateCURL = 1
[LockingNotify][229]---0/0/0
[RSSNetwork:23]=============unRet = 0
 APAssert: "unRet != 1", in file /home/chenyuxing/trunk_new/NetworkApplication/RSS/RSSInfo/RSSNetwork.cpp, at line 488
[CurlInit:210]========================m_unIsCreateCURL = 1
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
IP = 00000000
Subnet = 00ffffff
Gateway = 00000006
MAC = 8c:6d:50:55:df:4b
Routing tables
Destination     Gateway           Mask            Flags    Interface Genmask
0.0.0.0         0.0.0.0         255.255.255.0   U        eth0
127.0.0.0       127.0.0.1       255.0.0.0       UG       lo0
127.0.0.1       127.0.0.1                       U        lo0
Interface statistics
eth0    IP: 0.0.0.0, Broadcast: 0.0.0.255, Netmask: 255.255.255.0
        UP BROADCAST RUNNING MULTICAST MTU: 1500, Metric: 0
        Rx - Packets: 0, Bytes: 0, Tx - Packets: 0, Bytes: 0
lo0     IP: 127.0.0.1, Broadcast: 127.0.0.1, Netmask: 255.0.0.0
        UP LOOPBACK RUNNING MULTICAST MTU: 16384, Metric: 0
        Rx - Packets: 0, Bytes: 0, Tx - Packets: 0, Bytes: 0
[LockingNotify][229]---0/0/0
[LockingNotify][229]---0/0/0
```

</summary>


## boot recovery

When the app detects a corrupted (or simply modified) boot2, it copies the
recover copy (at 0x720100) over the main copy (at 0x20100).


## Extraction

Because the app image is stored in flash with some kind of encryption on top of
the LZMA compression, it's easiest to boot into a patched boot2, up to the
point when it has loaded the app (see `tools/patch-ecos.py` and
`flash/flash-ecos-mon-double.bin`), and then dump it from memory:

```
...
[readAndCheckImagePayload 81]ADIBLLzmaDecompress to:0x80000180===>tick:16504-----
[ADIBLLzmaDecompress 1231]LzmaDecode:  nRet:0
[readAndCheckImagePayload 86] ADIBLLzmaDecompress:  nRet:0, unOrgLen:18734944<==, tick:18273----
[readAndCheckImagePayload 112]ok
[LoaderCoreSPI_ExecuteCode 636]checkImageData result:0<<<<<
Welcome to lolmon
>
```

Right in the debug output we see that the app image is extracted to `0x80000180`
and it's 18734944 bytes long. We can then extract it from RAM and run the output
trough `tools/decode-hexdump.py`.

```
> rw 80000180 0x480000
80000180: 401a6800 00000000 335a007f 3c1b80f2 277b6680 037ad820 8f7b0000 03600008
800001a0: 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
800001c0: 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
```


## Versions

The version I have extracted is 18734944 bytes long and has the SHA256 hash of
`f424ac2d2d4633f24f06c972500a9e5872831f511f70d597268c5f097ee9ddd9`.


## Patching

To patch the app to start lolmon at some point:

- boot into patched boot2 (which starts lolmon after _loading_ the app, see
  `patch-ecos.py`)
  - optionally copy lolmon to a safe location `L`: `cp 83000000 81234560`
  - patch `j L` (encoded as `((L >> 2) & 0x03ffffff) | 0x08000000`) into
    locations in the app that I want to intercept
    - `ww 80875e5c 0x08c00000` to jump directly to `0x83000000`, which works too
  - jump into app (`call 80000224`)
- Once in the app, do whatever (e.g. dump MMIO space)


### Interesting patch points

 address     | description
-------------|------------------------------------------------------------------
`0x80875e5c` | Before Ethernet initialization
`0x8087593c` | After Ethernet link-up
