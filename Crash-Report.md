
Microsoft (R) Windows Debugger Version 10.0.22000.194 AMD64
Copyright (c) Microsoft Corporation. All rights reserved.


Loading Dump File [C:\Windows\MEMORY.DMP]
Kernel Bitmap Dump File: Kernel address space is available, User address space may not be available.

Symbol search path is: srv*
Executable search path is: 
Windows 10 Kernel Version 19041 MP (16 procs) Free x64
Product: WinNt, suite: TerminalServer SingleUserTS
Edition build lab: 19041.1.amd64fre.vb_release.191206-1406
Machine Name:
Kernel base = 0xfffff804`46a00000 PsLoadedModuleList = 0xfffff804`4762a230
Debug session time: Mon May  2 11:55:25.830 2022 (UTC - 7:00)
System Uptime: 0 days 0:08:27.502
Loading Kernel Symbols
...............................................................
.........Page 14417e not present in the dump file. Type ".hh dbgerr004" for details
.......................................................
................................................................
.....................
Loading User Symbols
PEB is paged out (Peb.Ldr = 00000059`b30d3018).  Type ".hh dbgerr001" for details
Loading unloaded module list
..........
For analysis of this file, run !analyze -v
2: kd> !analyze -v
*******************************************************************************
*                                                                             *
*                        Bugcheck Analysis                                    *
*                                                                             *
*******************************************************************************

KERNEL_MODE_HEAP_CORRUPTION (13a)
The kernel mode heap manager has detected corruption in a heap.
Arguments:
Arg1: 0000000000000011, Type of corruption detected
Arg2: ffffda89b5010100, Address of the heap that reported the corruption
Arg3: ffffda89c4f33f00, Address at which the corruption was detected
Arg4: 0000000000000000

Debugging Details:
------------------

Unable to load image \??\C:\Program Files\Norton Security\NortonData\22.22.2.10\Definitions\BASHDefs\20220428.021\BHDrvx64.sys, Win32 error 0n2
Unable to load image \??\C:\Windows\system32\Drivers\SYMEVENT64x86.SYS, Win32 error 0n2

KEY_VALUES_STRING: 1

    Key  : Analysis.CPU.mSec
    Value: 11499

    Key  : Analysis.DebugAnalysisManager
    Value: Create

    Key  : Analysis.Elapsed.mSec
    Value: 28514

    Key  : Analysis.Init.CPU.mSec
    Value: 2125

    Key  : Analysis.Init.Elapsed.mSec
    Value: 12887

    Key  : Analysis.Memory.CommitPeak.Mb
    Value: 87

    Key  : WER.OS.Branch
    Value: vb_release

    Key  : WER.OS.Timestamp
    Value: 2019-12-06T14:06:00Z

    Key  : WER.OS.Version
    Value: 10.0.19041.1


BUGCHECK_CODE:  13a

BUGCHECK_P1: 11

BUGCHECK_P2: ffffda89b5010100

BUGCHECK_P3: ffffda89c4f33f00

BUGCHECK_P4: 0

POOL_ADDRESS:  ffffda89c4f33f00 Nonpaged pool

FREED_POOL_TAG:  Mdl_

BLACKBOXBSD: 1 (!blackboxbsd)


BLACKBOXNTFS: 1 (!blackboxntfs)


BLACKBOXPNP: 1 (!blackboxpnp)


BLACKBOXWINLOGON: 1

PROCESS_NAME:  Minecraft.exe

STACK_TEXT:  
ffffb885`b8d39fc8 fffff804`46f8ec58     : 00000000`0000013a 00000000`00000011 ffffda89`b5010100 ffffda89`c4f33f00 : nt!KeBugCheckEx
ffffb885`b8d39fd0 fffff804`46f8ecb8     : 00000000`00000011 00000000`00000000 ffffda89`b5010100 fffff804`46ccb982 : nt!RtlpHeapHandleError+0x40
ffffb885`b8d3a010 fffff804`46f8e8e5     : 00000000`000000d0 ffffda89`c4f02000 00000000`00009000 fffff804`46c8cf60 : nt!RtlpHpHeapHandleError+0x58
ffffb885`b8d3a040 fffff804`46e51bfc     : 00000000`00009000 00500060`00000200 00000000`00000000 ffffa68e`caaf6200 : nt!RtlpLogHeapFailure+0x45
ffffb885`b8d3a070 fffff804`46c893f2     : ffffda89`b5010340 00000000`000000ff ffffda89`00000000 ffffda89`00000000 : nt!RtlpHpLfhSubsegmentFreeBlock+0x18659c
ffffb885`b8d3a120 fffff804`473b2149     : 00000000`00000000 ffffd86d`44e41800 00000000`00000000 01000000`00100000 : nt!ExFreeHeapPool+0x362
ffffb885`b8d3a200 fffff804`46c67aea     : ffffda89`c94d74b0 00000000`00000000 00000000`00000000 00000000`00000001 : nt!ExFreePool+0x9
ffffb885`b8d3a230 fffff804`42652fd1     : 00000000`00000001 ffffd100`2a3d4fb4 ffffa68e`c40f8011 00000000`00007f00 : nt!IoFreeMdl+0x9a
ffffb885`b8d3a260 fffff804`426617fd     : ffffda89`c94d74b0 fffff804`46c9afdb ffffb885`b8d3a3a8 fffff804`4265f925 : FLTMGR!FltpFreeMdlChain+0x39
ffffb885`b8d3a290 fffff804`42654370     : ffffb885`b8d3a400 ffffb885`b8d3a400 00000000`00000001 ffffda89`c21b8e80 : FLTMGR!FltpPerformPostCallbacksWorker+0xc10d
ffffb885`b8d3a360 fffff804`4268b955     : ffffb885`b8d3c000 ffffb885`b8d36000 ffffda89`d01c8500 fffff804`46ff6abe : FLTMGR!FltpPassThroughFastIo+0x320
ffffb885`b8d3a3e0 fffff804`4708e02f     : ffffda89`d0789e10 00000000`00000000 00000000`00000000 ffffda89`00000000 : FLTMGR!FltpFastIoRead+0x165
ffffb885`b8d3a490 fffff804`46e092b8     : 00000000`00000001 00000000`00000000 00000000`00000000 00000000`00000000 : nt!NtReadFile+0x37f
ffffb885`b8d3a570 fffff804`46dfb700     : fffff804`50ef709a 00000000`00000000 00000000`000000ff 00000000`00040293 : nt!KiSystemServiceCopyEnd+0x28
ffffb885`b8d3a778 fffff804`50ef709a     : 00000000`00000000 00000000`000000ff 00000000`00040293 fffff804`46c9afdb : nt!KiServiceLinkage
ffffb885`b8d3a780 fffff804`50eee57d     : ffffb885`b8d3a8e0 ffffb885`b8d3a8e0 00000000`00004000 ffffb885`b8d3a880 : BHDrvx64+0xf709a
ffffb885`b8d3a7f0 fffff804`50f8f028     : 00000000`00017fde ffffb885`b8d3acf0 00000000`00000000 00000000`00000f00 : BHDrvx64+0xee57d
ffffb885`b8d3a860 fffff804`50eee421     : ffffb885`b8d3c000 ffffb885`b8d3acf0 ffffb885`b8d3a910 00000000`00007fef : BHDrvx64+0x18f028
ffffb885`b8d3a8c0 fffff804`50eedb83     : 00000000`00017fde ffffa68e`cf45ecb0 ffffa68e`ae1fa4bb 00000000`000000c0 : BHDrvx64+0xee421
ffffb885`b8d3a920 fffff804`50ef9fbe     : ffffb885`b8d3acf0 00000000`00007fef 00000000`00000001 00000000`00000000 : BHDrvx64+0xedb83
ffffb885`b8d3a960 fffff804`50e6226c     : ffffa68e`cfb58cb0 ffffb885`b8d3aa99 ffffa68e`cf971cb0 ffffa68e`a62b2128 : BHDrvx64+0xf9fbe
ffffb885`b8d3a9a0 fffff804`50e75d50     : ffffb885`00000000 ffffb885`b8d3aa99 ffffa68e`cf971cb0 ffffa68e`c7fd9cb0 : BHDrvx64+0x6226c
ffffb885`b8d3a9e0 fffff804`50e797eb     : ffffa68e`c45df860 ffffa68e`c45df860 00000000`00007fef 00000000`00000000 : BHDrvx64+0x75d50
ffffb885`b8d3ab00 fffff804`50e683a4     : ffffb885`00000028 ffffb885`b8d3acf0 ffffa68e`00136b80 00000000`00135398 : BHDrvx64+0x797eb
ffffb885`b8d3ab90 fffff804`50e5ddf4     : ffffa68e`9cc1c590 ffffb885`b8d3acf0 ffffa68e`a584df20 ffffa68e`d493ed20 : BHDrvx64+0x683a4
ffffb885`b8d3ac30 fffff804`50e5dbf3     : ffffa68e`9ccadd40 ffffa68e`a5e2a800 ffffb885`b8d3acf0 ffffa68e`ca7766b0 : BHDrvx64+0x5ddf4
ffffb885`b8d3ac90 fffff804`50ecff1e     : fffff804`50f4b5c0 ffffa68e`a5e2a860 ffffa68e`99e189b8 ffffa68e`ca7766b0 : BHDrvx64+0x5dbf3
ffffb885`b8d3acc0 fffff804`50ecde68     : ffffa68e`ca7766b0 ffffb885`b8d3ae91 ffffb885`b8d3adf0 ffffb885`b8d3adc1 : BHDrvx64+0xcff1e
ffffb885`b8d3ad30 fffff804`50ecfadf     : ffffa68e`9ccad798 ffffa68e`a5e2a860 ffffb885`b8d3ad90 ffffb885`b8d3adf0 : BHDrvx64+0xcde68
ffffb885`b8d3ad60 fffff804`50f2aded     : 00000000`00000000 00000000`00000000 00000000`00000000 fffff804`50f25726 : BHDrvx64+0xcfadf
ffffb885`b8d3ad90 fffff804`50f25997     : 00000000`00000c38 fffff804`50f76a90 00000000`000001f4 ffffb885`b8d30c45 : BHDrvx64+0x12aded
ffffb885`b8d3add0 fffff804`50f23dd3     : 00000000`00000000 ffffb885`b8d3ae91 fffff804`50f76a90 fffff804`50e5b20c : BHDrvx64+0x125997
ffffb885`b8d3ae10 fffff804`50f202d9     : ffffa68e`9ccad7f0 00000000`00000000 ffffb885`b8d3b1e0 ffffa68e`cf890c38 : BHDrvx64+0x123dd3
ffffb885`b8d3aee0 fffff804`50f1ef5a     : 00000000`00000000 00000000`00000000 ffffb885`b8d3afb1 ffffa68e`a5e2a860 : BHDrvx64+0x1202d9
ffffb885`b8d3af30 fffff804`50f91b08     : 00000000`00000000 ffffa68e`a5e2a860 fffff804`50f5e9f0 ffffa68e`9ccad510 : BHDrvx64+0x11ef5a
ffffb885`b8d3aff0 fffff804`50eb6348     : fffff804`50f76a00 ffffb885`b8d3b190 00000000`00000000 ffffda89`c3af40f0 : BHDrvx64+0x191b08
ffffb885`b8d3b0a0 fffff804`50e056f2     : ffffb885`b8d3b220 fffff804`50e47d16 00000000`00000000 00000000`00000000 : BHDrvx64+0xb6348
ffffb885`b8d3b0e0 fffff804`50e08571     : fffff804`50f76a00 ffffa68e`9cca2000 ffffb885`b8d3b3e0 ffffa68e`9ccac8b0 : BHDrvx64+0x56f2
ffffb885`b8d3b120 fffff804`50e04a6d     : ffffb885`b8d3b3e0 00000000`00000000 ffffa68e`9cca2020 ffffb885`b8d3b3e0 : BHDrvx64+0x8571
ffffb885`b8d3b280 fffff804`50e9a578     : ffffb885`b8d3b3b8 ffffa68e`9cc1c980 ffffb885`b8d3b3e0 ffffb885`b8d3b3e0 : BHDrvx64+0x4a6d
ffffb885`b8d3b330 fffff804`50e9a466     : ffffb885`b8d3b4e0 fffff804`50e9a602 00000000`00000000 00000000`00040086 : BHDrvx64+0x9a578
ffffb885`b8d3b360 fffff804`50ea150a     : ffffb885`b8d3b500 ffffa68e`a9cca160 ffffb885`b8d3b4e0 ffffb885`b8d3b500 : BHDrvx64+0x9a466
ffffb885`b8d3b3b0 fffff804`50ea1b73     : ffffa68e`9cc1c9c8 00000000`00000000 ffff47b8`6286889e ffffda89`bc9d7860 : BHDrvx64+0xa150a
ffffb885`b8d3b480 fffff804`50ea1af0     : 00007ff7`5dec0000 ffffda89`d4d5fdf0 00000000`00000000 00000000`00000000 : BHDrvx64+0xa1b73
ffffb885`b8d3b4b0 fffff804`4ffbe0c9     : ffffa68e`9cdc1710 fffff804`4ffc3020 00000000`00000000 ffffda89`d4d5fde0 : BHDrvx64+0xa1af0
ffffb885`b8d3b520 fffff804`4ffbe338     : ffffa68e`9cdc1710 fffff804`4ffc3030 fffff804`4ffc3020 00000000`00000001 : SYMEVENT64x86+0xe0c9
ffffb885`b8d3b550 fffff804`4ffbe4a6     : ffffda89`d4d5fde0 ffffb885`b8d3b619 ffffb885`b8d3b6b0 fffff804`4ffc3020 : SYMEVENT64x86+0xe338
ffffb885`b8d3b580 fffff804`4ffb93c5     : fffff804`476ebfa0 ffffb885`b8d3b6b0 fffff804`476ebfa0 ffffda89`00501903 : SYMEVENT64x86+0xe4a6
ffffb885`b8d3b5b0 fffff804`47003b25     : ffffb885`b8d3b738 ffffda89`b81f09c0 ffffda89`d3007320 ffffb885`b8d3b7b0 : SYMEVENT64x86+0x93c5
ffffb885`b8d3b680 fffff804`470b7223     : 00000000`00000000 ffffa68e`d493e070 ffffb885`b8d3bb80 00000801`00000000 : nt!PsCallImageNotifyRoutines+0x165
ffffb885`b8d3b6f0 fffff804`470b6f8b     : ffff9200`fbf40180 ffff9200`fbf40180 ffffda89`d01c8500 00000000`7fffffff : nt!DbgkCreateThread+0x16f
ffffb885`b8d3b8d0 fffff804`46dff268     : ffff9200`fbf40180 ffffda89`d01c8500 ffff9200`fbf4b440 00000000`00000000 : nt!PspUserThreadStartup+0xbb
ffffb885`b8d3b9c0 fffff804`46dff1d0     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : nt!KiStartUserThread+0x28
ffffb885`b8d3bb00 00007ffb`955e2630     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : nt!KiStartUserThreadReturn
00000059`b32ffdf8 00000000`00000000     : 00000000`00000000 00000000`00000000 00000000`00000000 00000000`00000000 : 0x00007ffb`955e2630


SYMBOL_NAME:  BHDrvx64+f709a

MODULE_NAME: BHDrvx64

IMAGE_NAME:  BHDrvx64.sys

IMAGE_VERSION:  12.4.0.118

STACK_COMMAND:  .thread ; .cxr ; kb

BUCKET_ID_FUNC_OFFSET:  f709a

FAILURE_BUCKET_ID:  0x13a_11_Mdl__BHDrvx64!unknown_function

OS_VERSION:  10.0.19041.1

BUILDLAB_STR:  vb_release

OSPLATFORM_TYPE:  x64

OSNAME:  Windows 10

FAILURE_ID_HASH:  {c8243be0-e1e0-4dc3-87e3-492b6fbc3f06}

Followup:     MachineOwner
---------


