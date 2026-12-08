<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_manifest_milletwifi

<a id="english"></a>
## English

Repo manifest for a generic Android 11 build on the Samsung Galaxy Tab 4 8.0 Wi-Fi (milletwifi).

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository contains the `repo`-tool manifest for a ROM-agnostic Android 11 source tree for `milletwifi`. `default.xml` includes the AOSP platform manifest at the `android11-release` branch and appends the milletwifi device set: the Samsung device trees, the milletwifi kernel, and the vendor repositories from `github.com/mohammed-abdelghani`, all pinned to their `main` branches.

ROM-specific manifests live on dedicated branches: `lineage-18.1` carries the LineageOS 18.1 manifest, and `crdroid-11` carries the crDroid 11 manifest. This `main` branch intentionally contains no ROM identity.

## Status and verification scope

- Verified in this repository: `default.xml` parses cleanly (`python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`) and lists the expected remotes and projects.
- Not verified: `repo init`/`repo sync` (the `repo` tool is not installed on the documentation machine), the resolution of the included AOSP manifest at sync time, and any build. No hardware was attached.

## Features

- Generic manifest: AOSP platform sources plus device-side repositories only.
- Milletwifi device set: device trees, kernel, and vendor repositories on `main`.
- Hardware support dependencies pinned to their `lineage-18.1` branches (the only published branches of those mirrors).
- Per-ROM manifests on `lineage-18.1` and `crdroid-11` branches.

See [docs/01-architecture.md](docs/01-architecture.md) for the manifest structure.

## Architecture

```
+---------------------+        +--------------------------+        +----------------------+
| repo init -u <this> | -----> | synced source tree       | -----> | lunch                |
|   -b main           |        | (AOSP + device set)      |        | milletwifi-user      |
+---------------------+        +--------------------------+        +----------+-----------+
                                                                            |
                                              +-----------------------------+-----------------------------+
                                              |                             |                             |
                                     +--------v---------+          +--------v---------+          +--------v---------+
                                     | device/samsung/  |          | kernel/          |          | vendor/samsung/  |
                                     | milletwifi*      |          | milletwifi       |          | milletwifi*     |
                                     +------------------+          +------------------+          +------------------+
```

## Devices

| Device (codename / model) | SoC | Architecture | DTS file (kernel repo) | defconfig (kernel repo) | UART / console | Storage | Build verified | Runtime verified | Hardware status |
| ------------------------- | --- | ------------ | ---------------------- | ----------------------- | -------------- | ------- | -------------- | ---------------- | --------------- |
| milletwifi / SM-T330 (Tab 4 8.0 Wi-Fi) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` | `arch/arm/configs/milletwifi_defconfig` | Not documented | eMMC | No — sync not run | No | Not tested |

## Getting started

Requires the `repo` tool and `git`:

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_milletwifi.git -b main
repo sync -j$(nproc)
```

These commands were not executed in this environment (`repo` is not installed). After syncing, extract vendor blobs with `device/samsung/milletwifi/extract-files.sh` and build the `milletwifi` target per the [Android source build documentation](https://source.android.com/docs/setup/build/building).

## Repository layout

```
android_manifest_milletwifi/
├── default.xml          # generic manifest: AOSP include + milletwifi section
├── docs/                # project documentation
└── scripts/             # check-docs.sh tooling
```

## Customizing the manifest

Add or pin projects in `default.xml`; keep the milletwifi section at the end. Use `groups=` attributes to control which projects sync for which build variant; `repo sync` honors them via `-g` flags or the default group set.

## Known limitations

- `repo sync` was not executed; the full tree set is large and requires substantial disk space.
- The hardware-support dependencies are only published on `lineage-18.1` branches upstream; they are pinned explicitly in the manifest.
- The AOSP manifest is included at `refs/heads/android11-release`; a rolling branch, so exact revisions resolve at sync time.

## Safety and disclaimer

`repo sync` only writes inside the destination directory; it does not touch device hardware. Building and flashing images does — follow the warnings in the device repositories' documentation.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [docs/01-architecture.md](docs/01-architecture.md) | Manifest structure: remotes, revisions, includes, and the milletwifi project set |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_manifest_milletwifi`). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

The manifest XML files carry no license headers; this documentation is provided under Apache-2.0. The projects listed in the manifest carry their own licenses.

## Credits

The AOSP project for the platform manifest; the milletwifi device repositories for the device-specific projects.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

ملف manifest لأداة `repo` لبناء أندرويد 11 عام على Samsung Galaxy Tab 4 8.0 Wi-Fi (‏milletwifi‏).

[English](#english)

## نظرة عامة

يحتوي هذا المستودع على ملف manifest لأداة `repo` لشجرة مصدر أندرويد 11 عامة لـ `milletwifi`. يضمّن `default.xml` ملف manifest الخاص بـ AOSP على فرع `android11-release` ثم يُلحق مجموعة أجهزة milletwifi: أشجار أجهزة Samsung ومستودع نواة milletwifi ومستودعات المورد من `github.com/mohammed-abdelghani`، وكلها مثبتة على فروع `main`.

وتوجد manifests خاصة بأنظمة ROM على فروع مخصّصة: يحمل فرع `lineage-18.1` ملف manifest الخاص بـ LineageOS 18.1، ويحمل فرع `crdroid-11` ملف manifest الخاص بـ crDroid 11. أما فرع `main` هذا فلا يحمل أي هوية نظام ROM عمدًا.

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: أن `default.xml` يُحلَّل بنجاح (`python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`) وأنه يسرد الأجهزة البعيدة والمشاريع المتوقعة.
- لم يتم التحقق من: `repo init`/`repo sync` (‏أداة `repo` غير مثبتة على جهاز التوثيق)، وحلّ ملف manifest المضمَّن من AOSP وقت المزامنة، وأي بناء. لم يُوصَل عتاد.

## المزايا

- manifest عام: مصادر منصة AOSP إضافة إلى مستودعات جانب الجهاز فقط.
- مجموعة أجهزة milletwifi: أشجار الأجهزة والنواة ومستودعات المورد على `main`.
- تبعيات دعم العتاد مثبتة على فروع `lineage-18.1` (‏الفروع الوحيدة المنشورة لتلك المرايا).
- manifests خاصة بكل ROM على فرعي `lineage-18.1` و`crdroid-11`.

راجع [docs/01-architecture.md](docs/01-architecture.md) لهيكل الـ manifest.

## المعمارية

```
+---------------------+        +--------------------------+        +----------------------+
| repo init -u <this> | -----> | synced source tree       | -----> | lunch                |
|   -b main           |        | (AOSP + device set)      |        | milletwifi-user      |
+---------------------+        +--------------------------+        +----------+-----------+
                                                                            |
                                              +-----------------------------+-----------------------------+
                                              |                             |                             |
                                     +--------v---------+          +--------v---------+          +--------v---------+
                                     | device/samsung/  |          | kernel/          |          | vendor/samsung/  |
                                     | milletwifi*      |          | milletwifi       |          | milletwifi*     |
                                     +------------------+          +------------------+          +------------------+
```

## الأجهزة

| الجهاز (الاسم الرمزي / الطراز) | المعالج | المعمارية | ملف DTS (مستودع النواة) | defconfig (مستودع النواة) | UART / وحدة التحكم | التخزين | التحقق من البناء | التحقق من التشغيل | حالة العتاد الفعلي |
| ----------------------------- | ------ | --------- | ---------------------- | ------------------------ | ------------------ | ------- | ---------------- | ----------------- | ----------------- |
| milletwifi / SM-T330 (‏Tab 4 8.0 Wi-Fi) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` | `arch/arm/configs/milletwifi_defconfig` | غير موثّق | eMMC | لا — المزامنة لم تُنفَّذ | لا | لم يُختبر |

## البدء السريع

يتطلب الأمر أداة `repo` و`git`:

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_milletwifi.git -b main
repo sync -j$(nproc)
```

لم تُنفَّذ هذه الأوامر في هذه البيئة (`repo` غير مثبتة). وبعد المزامنة، استخرج ملفات المورد عبر `device/samsung/milletwifi/extract-files.sh` وابنِ هدف `milletwifi` وفق [وثائق بناء مصدر أندرويد](https://source.android.com/docs/setup/build/building).

## هيكل المستودع

```
android_manifest_milletwifi/
├── default.xml          # manifest عام: تضمين AOSP + قسم milletwifi
├── docs/                # وثائق المشروع
└── scripts/             # أدوات check-docs.sh
```

## تخصيص الـ manifest

أضف أو ثبّت المشاريع في `default.xml`؛ وأبقِ قسم milletwifi في النهاية. واستخدم سمات `groups=` للتحكم في المشاريع التي تُزامَن لكل متغير بناء؛ فـ `repo sync` يحترمها عبر رايات `-g` أو مجموعة الافتراضي.

## القيود المعروفة

- لم تُنفَّذ `repo sync`؛ فشجرة المشاريع الكاملة كبيرة وتتطلب مساحة قرص كبيرة.
- تبعيات دعم العتاد منشورة على فروع `lineage-18.1` فقط في المنبع؛ وهي مثبتة صراحة في الـ manifest.
- ملف manifest الخاص بـ AOSP مضمَّن على `refs/heads/android11-release`؛ وهو فرع متدحرج لذا تُحَل المراجعات الدقيقة وقت المزامنة.

## السلامة وإخلاء المسؤولية

`repo sync` تكتب فقط داخل مجلد الوجهة؛ ولا تمس عتاد الجهاز. أما البناء والفلاش فيمسّان العتاد — اتبع تحذيرات وثائق مستودعات الجهاز.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [docs/01-architecture.md](docs/01-architecture.md) | هيكل الـ manifest: الأجهزة البعيدة والمراجعات والتضمينات ومجموعة مشاريع milletwifi |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_manifest_milletwifi`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) و[SECURITY.md](SECURITY.md).

## الترخيص

ملفات manifest XML بلا ترويسات ترخيص؛ وتُقدَّم هذه الوثائق بموجب Apache-2.0. والمشاريع المدرجة في الـ manifest تحمل تراخيصها الخاصة.

## الاعتمادات

مشروع AOSP لملف manifest الخاص بالمنصة؛ ومستودعات أجهزة milletwifi للمشاريع الخاصة بالجهاز.

</div>
