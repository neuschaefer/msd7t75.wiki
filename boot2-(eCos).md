The vendor-provided boot2 stage is a eCos image at 2.9 MiB uncompressed, which
is responsible for the following things:

- Load the app image from flash
- decrypt it(?)
- LZMA decompress it
- disable all interrupts and jump into it


## Boot recovery

Two copies of boot2 are stored in flash:

- The main copy at 0x20100 (header at 0x20000)
- The recovery copy at 0x720100 (header at 0x720000)

boot1 always loads the main copy, and under certain circumstances, the [[app]]
copies the recovery into the main.


### What happens when you patch/"corrupt" both copies

<details>
<summary>Boot log of `flash/flash-ecos-mon-double.bin` (when the "signature verification" error isn't ignored in patch-ecos.py)</summary>

```
decomp
done
done
[cyg_net_init] Init: mbinit(0x00000000)
[cyg_net_init] Init: cyg_net_init_devs(0x00000000)
Init device 'pcnet_eth0'
[cyg_net_init] Init: loopattach(0x00000000)
[cyg_net_init] Init: ifinit(0x00000000)
[cyg_net_init] Init: domaininit(0x00000000)
[cyg_net_init] Init: cyg_net_add_domain(0x822e53f0)
New domain internet at 0x00000000
[cyg_net_init] Init: cyg_net_add_domain(0x822e4fb8)
New domain route at 0x00000000
[cyg_net_init] Init: call_route_init(0x00000000)
[cyg_net_init] Done
[eCos][CPU INFO] : CPU Clock = 1000000000 : RTC Period = 500000
test ..............

board info E_MI_SYS_BOARD_INFO_ID_AUDIO_PATH_MAIN_SPEAKER = 0x30, 
[MsOS_CPU_DisableInterrupt][3392] MsOS_CPU_DisableInterrupt is not supported
[MsOS_CPU_RestoreInterrupt][3413] MsOS_CPU_RestoreInterrupt is not supported
[MsOS_CPU_DisableInterrupt][3392] MsOS_CPU_DisableInterrupt is not supported
[MsOS_CPU_DisableInterrupt][3392] MsOS_CPU_DisableInterrupt is not supported
[MsOS_CPU_RestoreInterrupt][3413] MsOS_CPU_RestoreInterrupt is not supported
[MsOS_CPU_RestoreInterrupt][3413] MsOS_CPU_RestoreInterrupt is not supported
[35m[eCos] UtopiaInit[m

[35mFunction = SARRegisterToUtopia, Line = 1999, SAR Register finished[m
[eCos][MApi Set CPU INFO] : CPU Clock = 1000000000 : RTC Period = 500000
Wrong hash key

666600016666
Auth NG

===========================================================================
===========================================================================
===========================================================================
===========================================================================

booter_sys_init==>
ADISYSSetCfg:eRet = 0x0
ÿFlash is detected (0x0504, 0xC2, 0x20, 0x18)
booter_sys_init<====
booter_cfg_irdeto_flash==>
MDrv_SERFLASH_GetInfo()
	u32AccessWidth = 1
	u32TotalSize   = 16777216
	u32SecNum      = 256
	u32SecSize     = 65536

=======================================================
[BOOTER]0x00000000----0x0011fc00
=======================================================
[LOADER]0xffffffff----0xffffffff
=======================================================
[-BBCB-]0x0011fc00----0x00000024
=======================================================
[--UK--]0x00120000----0x00010000
=======================================================
[Varant]0xffffffff----0xffffffff
=======================================================
[EEPROM]0x00130000----0x00010000----0x00000800
=======================================================
[LOADPT]0x00000000----0x00000400
=======================================================
[RESET-]0x00000400----0x00000100
=======================================================
[SYSSET]0x00000500----0x00000100
=======================================================
[-LOGO-]0x00180000----0x00020000
=======================================================
[--App-]0x001a0000----0x00a00000
=======================================================
[ADIBLVirEEPROMRegister 269]ii:0 index:2, flashAddr:0x120000 ok!
[booter_cfg_irdeto_flash 222]ADIIrdetoBLFlashInfoConfigV5 g_IrdflashCfg.m_stFshVariantv5.m_unStartAddress(0xffffffff) :-3 
booter_cfg_irdeto_flash nRet:0<====
booter_vir_eeprom_init==>
[booter_vir_eeprom_init 88]0x130000 0x10000 0x800 
booter_vir_eeprom_init nRet:0<====
booter_set_resolution==>
[ADIBLIrdetoGetSYSSettingV5 24] <0x500, 0x100, 0x1>!
[ADIBLIrdetoGetSYSSettingV5 36] crc<0x57aa16e> OK!
[booter_set_resolution 243]@SD:4 HD:21 
MDrv_PNL_Init u32PnlRiuBaseAddr = bf200000
MDrv_PNL_Init u32PMRiuBaseAddr = bf000000
[_MDrv_PNL_Init_LPLL][323]pstPanelInitData->u16Width=1280, pstPanelInitData->u16Height=720
[_MDrv_PNL_Init_LPLL][325]u16HTotal=1980,u16VTotal=750,pstPanelInitData->u16HTotal=1980,pstPanelInitData->u16VTotal=750, u16DefaultVFreq=500
[_MDrv_PNL_Init_Output_Dclk][369]pstPanelInitData->u16Width=1280, pstPanelInitData->u16Height=720
[_MDrv_PNL_Init_Output_Dclk][371]u16HTotal=1980,u16VTotal=750,pstPanelInitData->u16HTotal=1980,pstPanelInitData->u16VTotal=750, u16DefaultVFreq=500
[XC,Version][0;36m 00709801
 [mno need to patch
[0;31m[_XCLiteIoctl][5642] Command 203 is not existed[0m
[0;31m[_XCLiteIoctl][5643] XC Lite version is currently in use, Please register cmd 203 in XCOpenLite![0m
UTOPIA ASSERT: 0, apiXC_v2.c _XCLiteIoctl 5644
Obtain XC engine fail

[CPU INFO] cpu openCPUIoctl - MDrv_CMD_CPU_QueryClock

[utopia info] close module id: MODULE_CPU
DAC eTiming =4
DAC Panel Table Index =4
DAC eTiming =4
HDMITx eTiming =5
[0;31m[_XCLiteIoctl][5642] Command 12 is not existed[0m
[0;31m[_XCLiteIoctl][5643] XC Lite version is currently in use, Please register cmd 12 in XCOpenLite![0m
UTOPIA ASSERT: 0, apiXC_v2.c _XCLiteIoctl 5644
Obtain XC engine fail
[0;31m[_XCLiteIoctl][5642] Command 12 is not existed[0m
[0;31m[_XCLiteIoctl][5643] XC Lite version is currently in use, Please register cmd 12 in XCOpenLite![0m
UTOPIA ASSERT: 0, apiXC_v2.c _XCLiteIoctl 5644
Obtain XC engine fail
[VE info] VE open
[Hal_VE_EnableDI][1659] bEnable = 0, bIsDNR2VE = 0
Swayer s32CustomerPoolID=1985216514

[GOP INFO] gop open
Set to Mixer 
Set to Mixer 
booter_set_resolution<==
booter_ir_panel_key_set==>
booter_ir_panel_key_set<==
booter_panel_display==>
booter_panel_display<==
booter_ir_config==>
booter_ir_config<==
booter_osg_init==>
booter_osg_init nRet:0<==
booter_logo_display====>
[booter_logo_display 158]m_unStartAddress:0x180000 
booter_logo_display nRet:0<====
booter_enter_irdeto_booter==>

===========================================================================
===========================================================================
[Irdeto BL LIB]VER:05.01---SVN:10418---TIME:2016-07-27 15:24:26
===========================================================================
===========================================================================

[LoaderCoreSPI_GetResetType 355]get:0xaa
[BSTRAP_CheckKeySequence 329](0)ReadKey unKey:0, unKEYOK:13, unKEYUP:38
[BBCB_GetBBCB 99]result:0x0 
[BSTRAP_CheckAndSetDownloadType 427]LC_ReadLoaderPartition result:0
[LoaderCoreSPI_GetPSModifyFlag 464]get:0xa5
[LoaderCoreSPI_UART_Read 57]<0--------4>, tick:3505
[BSTRAP_CheckAndSetDownloadType 501]enableOtaDownload:0x0
[BSTRAP_CheckAndSetDownloadType 553]result:0x0
[BBCB_GetBBCB 99]result:0x0 
[BBCB_GetBBCB 99]result:0x0 
[BSTRAP_CheckAndSetDownloadType 562]Write LOADERPT result:0x0
[BSTRAP_CheckAndSetDownloadType 571]result:0x0
[BBCB_GetBBCB 99]result:0x0 
[LoaderCoreSPI_Module_GetModuleIdList 53]LoaderCoreSPI_ReadAndCheckImageHeader result:0xfffffffe==> 
[BSTRAP_BootCheck 644]moduleCount:1, factoryStatus:0
Call MI_CIPHER_Open success(eCaVid = 4)
[LoaderCoreSPI_Device_GetChecksum 140]--MAC(len:18,rtn:0): 587a9d11 3dcad776 de8ccfbb 1d61e9c2 tick:3591<<<<
Call MI_CIPHER_Open success(eCaVid = 4)
[LoaderCoreSPI_Device_GetChecksum 133]--MAC(len:128,rtn:0): 4b938326 b660339f 12d03b72 51b9a852 tick:12198<<<<
&[Module_mng] Error: Signature verification failed! algorithm = 1
[Module_mng] Error checking module payload on checking the existing module #32!
[BSTRAP] Error verifying existing module #32!
[BBCB_GetBBCB 99]result:0x0 
Call MI_CIPHER_Open success(eCaVid = 4)
[LoaderCoreSPI_Device_GetChecksum 140]--MAC(len:18,rtn:0): 298c1afd 98194e12 75cd7a28 fbf6dc9c tick:12230<<<<
Call MI_CIPHER_Open success(eCaVid = 4)
[LoaderCoreSPI_Device_GetChecksum 140]--MAC(len:132,rtn:0): 74a1e3a3 2364083a ea233c7d b6ced0a6 tick:12293<<<<
[BBCB_GetBBCB 99]result:0x0 
[BBCB_GetBBCB 99]result:0x0 
[LoaderCoreAPI_StartBootStrap 243] BSTRAP_ErrHandler over
[LoaderCoreAPI_StartBootStrap 256] call LoaderCoreSPI_ExecuteCode>>>>>>>>>>
[LoaderCoreSPI_ExecuteCode 593]<<LOADER>> at:0xffffffff, tick:16372>>>>>
[LoaderCoreSPI_ExecuteCode 596]BOOT+LOADER one image!! 
************************ Start TSP_Init ************************
 <FWTSP> : Reset TSP CPU Success.
>> FwVersion:00412300 , Date:20130725 
************************* End TSP_Init *************************
[31mGo through DSCMB
[m=========================== Broadcast Type List ==========================
 0x0 -> BROADCAST_TYPE_NOT_SEETING
 0x1 -> DVBC
 0x2 -> DVBT
 0x3 -> DVBT2
 0x4 -> ISDBT
 0x5 -> DVBS
 0x6 -> ATSC
 0x7 -> J83B
 0xa -> DTMB
========================== End Broadcast Type List =======================
MDrv_IIC_Init  PORT  1 
MDrv_IIC_InitPort0: OK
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
Usb init
[NCM]The allocted address is 0xa72cb7b0
Init Software Timer ok 
Init USB MSC
[USB] MS USB Host Lib for KIRIN only
Init chip KIRIN, port 0
[USB] constant upll NLib usb_init start, UTMI base 0xbf207500, USBC base 0xbf200e00, UHC base 0xbf204800, USBBC base 0xbf226e00
ehci_hcd (CPE_AMBA) at 0x0xbf204800, irq 7
new USB Bus, assigned pBus number 1
pQh: 0xa72cc000, pQh->qh_dma_addr: 0x072cc000
Allocate a non-cacheable memory pool for periodic frame list array 0xa72ce000, size 1024
qh dma addr: 0x072cc000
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

Usb start EX..., pRootHub = 82282dd0

Init UTask EX>> ... port 0 starting
chip KIRIN, port 1
[USB] constant upll NLib usb_init start, UTMI base 0xbf207400, USBC base 0xbf200f00, UHC base 0xbf201a00, USBBC base 0xbf226e80
ehci_hcd (CPE_AMBA) at 0x0xbf201a00, irq 94
new USB Bus, assigned pBus number 2
pQh: 0xa72d0000, pQh->qh_dma_addr: 0x072d0000
Allocate a non-cacheable memory pool for periodic frame list array 0xa72d2000, size 1024
qh dma addr: 0x072d0000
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

Usb start EX..., pRootHub = 82282c70

[LoaderCoreSPI_ExecuteCode 601]ADIPlatformInitDelay UTask EX>> ... port 1 starting
Rst:0, >>>>>loader>>>>>
[BBCB_GetBBCB 99]result:0x0 
[BBCB_GetBBCB 99]result:0x0 
[BBCB_GetBBCB 99]result:0x0 
[BBCB_GetBBCB 99]result:0x0 
[BBCB_GetBBCB 99]result:0x0 
[LoaderCoreSPI_LoaderGui_ShowMainFrame 401]LoaderCoreAPI_GetDownloadSequenceNumber ERROR:0 dsn:15!!!!
[BBCB_GetBBCB 99]result:0x0 
[LoaderCoreSPI_LoaderGui_ShowMainFrame 404]LoaderCoreAPI_GetVariant ERROR:0 variant360 sub0!!!!
T2 dsp reg init ok
[createUpdateLoaderGuiTimer 141] result:0 
[createUpdateLoaderGuiTimer 146] result:0 
[LoaderCoreAPI_StartBootLoader 197]downloadType:2 !!!
[BBCB_GetBBCB 99]result:0x0 
[BBCB_GetBBCB 99]result:0x0 
[LoaderCoreSPI_DEMUX_Init 649]g_hFilterSignal:0xffffffff, hReceiveDataTask:0xffffffff>>>>>>>>
[LoaderCoreSPI_DEMUX_Init 676]g_hFilterSignal:0x0, hReceiveDataTask:0x2<<<<<<<<
++++++ADITunerConnect 1068
++++++ADITunerConnect 1077
++++++ADITunerConnect 1086
++++++ADITunerConnect 1102
++++++ADITunerConnect 1108
=========================== Broadcast Type List ==========================
 0x0 -> BROADCAST_TYPE_NOT_SEETING
 0x1 -> DVBC
 0x2 -> DVBT
 0x3 -> DVBT2
 0x4 -> ISDBT
 0x5 -> DVBS
 0x6 -> ATSC
 0x7 -> J83B
 0xa -> DTMB
========================== End Broadcast Type List =======================
dvbt dsp reg init ok
[LC_OpenDemux 131] result:0
[LC_OpenDemux 147] result:0
[LC_StartDemux 197]LoaderCoreSPI_Semaphore_Open>>>>>>>>>>>>>>>>>>>>>>>>>>OK
[LoaderCoreSPI_DEMUX_StartChannel 270]u32CurrectFilterSsuFlag:0x80000001
[otaTunerCallback 117]signed searching
[otaTunerCallback 117]signed searching
[otaTunerCallback 117]signed searching
```

</details>

In this case, it gets stuck in otaTunerCallback (occasionally rebooting) and
doesn't end up loading/decompressing the app.
