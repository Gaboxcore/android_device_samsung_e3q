# OrangeFox Recovery device tree for Samsung Galaxy S24 Ultra

Public device configuration for the Samsung Galaxy S24 Ultra **SM-S928B (`e3q`)**, maintained by **GaBO**. This tree documents the adaptation for **EZL1 / One UI 9 (Android 17)**. The recovery release was built from [OrangeFox `fox_12.1` at `8d3349a9`](https://gitlab.com/OrangeFox/bootable/recovery/-/commit/8d3349a974abf4da7e477d2f590386566ede1d5e).

## Device configuration

- Samsung Snapdragon platform (Pineapple)
- Samsung Linux **6.1.162 EZL1** kernel baseline
- Portrait theme with a logical height of **2400** to correct the recovery layout and on-screen keyboard
- Device mount tables, recovery init configuration, and recovery module load list

## Scope

The tree is intended for `device/samsung/e3q` in an OrangeFox build workspace. It references the [TeamWin Qualcomm recovery common tree](https://github.com/TeamWin/android_device_qcom_twrp-common) on the `android-12.1` branch.

Building a device image requires the OrangeFox build workspace and separately supplied, authorized EZL1 kernel, device trees, and modules. This repository contains source configuration. For installation packages and release notes, see the [OrangeFox thread on XDA](https://xdaforums.com/t/recovery-unofficial-sm-s928b-ezl1-orangefox-r12-0-for-galaxy-s24-ultra.4814828/#post-90876952).

## Credits

- [TeamWin and Archer3770](https://github.com/TeamWin/android_device_samsung_e3q) for the original e3q device tree
- OrangeFox Recovery Project and contributors
- Samsung for the EZL1 kernel and firmware components
- GaBO for the OrangeFox adaptation and device testing

The files retain their original copyright and license notices.
