<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_manifest_milletwifi

<a id="english"></a>
## English

Repo manifest for building Pixel Experience on the Samsung Galaxy Tab 4 8.0 Wi-Fi (milletwifi).

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository contains the `repo`-tool manifest for a Pixel Experience (Android 10) source tree for `milletwifi`. `default.xml` mirrors the upstream Pixel Experience manifest and appends `snippets/milletwifi.xml`, which pulls the Samsung device trees, the milletwifi kernel, and the vendor repositories from `github.com/mohammed-abdelghani` on their `pe-10` branches, plus the hardware-support dependencies from the LineageOS mirrors.

Other branches carry the other ROM manifests: `main` is the generic Android manifest and `lineage-17.1` is the LineageOS 18.1 manifest.

## Status and verification scope

- Verified in this repository: all four XML files parse cleanly (`python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`) and the milletwifi projects are pinned to `refs/heads/pe-10`.
- Not verified: `repo init`/`repo sync` (the `repo` tool is not installed on the documentation machine), resolution of the Pixel Experience remotes at sync time, and any build. No hardware was attached.

## Features

- Pixel Experience platform sources via the `github` and `gitlab` remotes (Pixel Experience's own repositories at `11.0`).
- LineageOS 18.1 base projects via `snippets/lineage.xml`, matching Pixel Experience's upstream base.
- Milletwifi device set on `pe-10` branches: device trees, kernel, and vendor repositories.
- Hardware support dependencies (`msm8226-common`, `qcom-common`, `hardware/samsung`, `timekeep`) pinned to their `lineage-17.1` branches.

See [docs/01-architecture.md](docs/01-architecture.md) for the manifest structure.

## Architecture

```mermaid
flowchart LR
    RI["repo init -u this manifest -b pe-10"] --> ST["synced source tree<br/>(Pixel Experience + device set)"]
    ST --> LG["lunch aosp_milletwifi"]
    LG --> D["device/samsung/milletwifi*"]
    LG --> K["kernel/milletwifi"]
    LG --> V["vendor/samsung/milletwifi*"]
```

## Devices

| Device (codename / model) | SoC | Architecture | DTS file (kernel repo) | defconfig (kernel repo) | UART / console | Storage | Build verified | Runtime verified | Hardware status |
| ------------------------- | --- | ------------ | ---------------------- | ----------------------- | -------------- | ------- | -------------- | ---------------- | --------------- |
| milletwifi / SM-T330 (Tab 4 8.0 Wi-Fi) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` | `arch/arm/configs/aosp_milletwifi_defconfig` | Not documented | eMMC | No — sync not run | No | Not tested |

## Getting started

Requires the `repo` tool and `git`:

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_milletwifi.git -b pe-10
repo sync -j$(nproc)
```

These commands were not executed in this environment (`repo` is not installed). After syncing, extract vendor blobs with `device/samsung/milletwifi/extract-files.sh` and build the `aosp_milletwifi` target per the [Android source build documentation](https://source.android.com/docs/setup/build/building).

## Repository layout

```
android_manifest_milletwifi/
├── default.xml              # Pixel Experience manifest + milletwifi include
├── snippets/
│   ├── pixel.xml          # Pixel Experience platform overrides
│   ├── lineage.xml          # LineageOS 18.1 base additions
│   └── milletwifi.xml       # milletwifi device set
├── docs/                    # project documentation
└── scripts/                 # check-docs.sh tooling
```

## Customizing the manifest

Add or pin projects in `snippets/milletwifi.xml`; keep the milletwifi section grouped at the end of the include order. Use `groups=` attributes to control which projects sync for which build variant; `repo sync` honors them via `-g` flags or the default group set.

## Known limitations

- `repo sync` was not executed; the full tree set is large and requires substantial disk space.
- The `github` remote uses a relative fetch (`..`), which resolves against this repository's URL on GitHub; cloning the manifest elsewhere requires adjusting the fetch URL.
- The hardware-support dependencies are only published on `lineage-17.1` branches upstream; they are pinned explicitly in `snippets/milletwifi.xml`.
- Whether the resulting tree builds a bootable Pixel Experience image for `milletwifi` is unverified; the device trees derive from the LineageOS 18.1 port.

## Safety and disclaimer

`repo sync` only writes inside the destination directory; it does not touch device hardware. Building and flashing images does — follow the warnings in the device repositories' documentation.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [docs/01-architecture.md](docs/01-architecture.md) | Manifest structure: remotes, revisions, snippets, and the milletwifi project set |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_manifest_milletwifi`). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

The manifest XML files carry no license headers; this documentation is provided under Apache-2.0, consistent with the upstream Pixel Experience manifest convention. The projects listed in the manifest carry their own licenses.

## Credits

Pixel Experience for the base manifest structure and platform repositories; LineageOS for the 18.1 base the port derives from; the milletwifi device repositories for the device-specific projects.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

ملف manifest لأداة `repo` لبناء Pixel Experience على Samsung Galaxy Tab 4 8.0 Wi-Fi (‏milletwifi‏).

[English](#english)

## نظرة عامة

يحتوي هذا المستودع على ملف manifest لأداة `repo` لشجرة مصدر Pixel Experience (أندرويد 11) لـ `milletwifi`. يعكس `default.xml` ملف manifest الخاص بـ Pixel Experience في المنبع ثم يُلحق `snippets/milletwifi.xml` الذي يسحب أشجار أجهزة Samsung ومستودع نواة milletwifi ومستودعات المورد من `github.com/mohammed-abdelghani` على فروع `pe-10`، إضافة إلى تبعيات دعم العتاد من مرايا LineageOS.

وتوجد manifests لأنظمة ROM أخرى على فروع مستقلة: فرع `main` هو الـ manifest العام لأندرويد، وفرع `lineage-17.1` هو manifest الخاص بـ LineageOS 18.1.

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: أن ملفات XML الأربعة تُحلَّل بنجاح (`python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`) وأن مشاريع milletwifi مثبتة على `refs/heads/pe-10`.
- لم يتم التحقق من: `repo init`/`repo sync` (‏أداة `repo` غير مثبتة على جهاز التوثيق)، وحلّ أجهزة Pixel Experience البعيدة وقت المزامنة، وأي بناء. لم يُوصَل عتاد.

## المزايا

- مصادر منصة Pixel Experience عبر الجهازين `github` و`gitlab` (‏مستودعات Pixel Experience على `11.0`).
- مشاريع قاعدة LineageOS 18.1 عبر `snippets/lineage.xml`، بما يطابق قاعدة Pixel Experience في المنبع.
- مجموعة أجهزة milletwifi على فروع `pe-10`: أشجار الأجهزة والنواة ومستودعات المورد.
- تبعيات دعم العتاد (`msm8226-common` و`qcom-common` و`hardware/samsung` و`timekeep`) مثبتة على فروع `lineage-17.1`.

راجع [docs/01-architecture.md](docs/01-architecture.md) لهيكل الـ manifest.

## المعمارية

```
+---------------------+        +--------------------------+        +----------------------+
| repo init -u <this> | -----> | synced source tree       | -----> | lunch                |
|   -b pe-10     |        | (Pixel Experience + device set)   |        | aosp_milletwifi   |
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
| milletwifi / SM-T330 (‏Tab 4 8.0 Wi-Fi) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` | `arch/arm/configs/aosp_milletwifi_defconfig` | غير موثّق | eMMC | لا — المزامنة لم تُنفَّذ | لا | لم يُختبر |

## البدء السريع

يتطلب الأمر أداة `repo` و`git`:

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_milletwifi.git -b pe-10
repo sync -j$(nproc)
```

لم تُنفَّذ هذه الأوامر في هذه البيئة (`repo` غير مثبتة). وبعد المزامنة، استخرج ملفات المورد عبر `device/samsung/milletwifi/extract-files.sh` وابنِ هدف `aosp_milletwifi` وفق [وثائق بناء مصدر أندرويد](https://source.android.com/docs/setup/build/building).

## هيكل المستودع

```
android_manifest_milletwifi/
├── default.xml              # manifest الخاص بـ Pixel Experience + تضمين milletwifi
├── snippets/
│   ├── pixel.xml          # تجاوزات منصة Pixel Experience
│   ├── lineage.xml          # إضافات قاعدة LineageOS 18.1
│   └── milletwifi.xml       # مجموعة أجهزة milletwifi
├── docs/                    # وثائق المشروع
└── scripts/                 # أدوات check-docs.sh
```

## تخصيص الـ manifest

أضف أو ثبّت المشاريع في `snippets/milletwifi.xml`؛ وأبقِ قسم milletwifi مجمّعًا في نهاية ترتيب التضمين. واستخدم سمات `groups=` للتحكم في المشاريع التي تُزامَن لكل متغير بناء؛ فـ `repo sync` يحترمها عبر رايات `-g` أو مجموعة الافتراضي.

## القيود المعروفة

- لم تُنفَّذ `repo sync`؛ فشجرة المشاريع الكاملة كبيرة وتتطلب مساحة قرص كبيرة.
- يستخدم الجهاز البعيد `github` جلبًا نسبيًا (`..`) يُحَل بالنسبة إلى رابط هذا المستودع على GitHub؛ والاستنساخ من مكان آخر يتطلب تعديل رابط الجلب.
- تبعيات دعم العتاد منشورة على فروع `lineage-17.1` فقط في المنبع؛ وهي مثبتة صراحة في `snippets/milletwifi.xml`.
- لم يُتحقق مما إذا كانت الشجرة الناتجة تبني صورة Pixel Experience قابلة للإقلاع لـ `milletwifi`؛ فأشجار الأجهزة مشتقة من نقل LineageOS 18.1.

## السلامة وإخلاء المسؤولية

`repo sync` تكتب فقط داخل مجلد الوجهة؛ ولا تمس عتاد الجهاز. أما البناء والفلاش فيمسّان العتاد — اتبع تحذيرات وثائق مستودعات الجهاز.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [docs/01-architecture.md](docs/01-architecture.md) | هيكل الـ manifest: الأجهزة البعيدة والمراجعات والأجزاء ومجموعة مشاريع milletwifi |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_manifest_milletwifi`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) و[SECURITY.md](SECURITY.md).

## الترخيص

ملفات manifest XML بلا ترويسات ترخيص؛ وتُقدَّم هذه الوثائق بموجب Apache-2.0، اتساقًا مع اصطلاح manifest الخاص بـ Pixel Experience في المنبع. والمشاريع المدرجة في الـ manifest تحمل تراخيصها الخاصة.

## الاعتمادات

Pixel Experience لبنية الـ manifest الأساسية ومستودعات المنصة؛ وLineageOS للقاعدة 18.1 التي يُشتق منها النقل؛ ومستودعات أجهزة milletwifi للمشاريع الخاصة بالجهاز.

</div>
