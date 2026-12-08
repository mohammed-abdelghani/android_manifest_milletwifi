<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_manifest_milletwifi

<a id="english"></a>
## English

Repo manifest for building LineageOS 18.1 on the Samsung Galaxy Tab 4 8.0 Wi-Fi (milletwifi).

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository contains the `repo`-tool manifest that describes the full LineageOS 18.1 (Android 11) source tree for `milletwifi`. `default.xml` lists the upstream AOSP/LineageOS projects and ends with a milletwifi section that pulls the Samsung device trees, the milletwifi kernel, and the vendor repositories from `github.com/mohammed-abdelghani`. `snippets/lineage.xml` adds the LineageOS-specific projects (CAF hardware groups, LineageOS apps, infrastructure, and tools).

The default revision is `refs/heads/lineage-18.1` on the `github` remote.

## Status and verification scope

- Verified in this repository: both XML files parse cleanly (`python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`), project counts, remotes, and the milletwifi project list.
- Not verified: `repo init`/`repo sync` (the `repo` tool is not installed on the documentation machine) and any build. No hardware was attached.

## Features

- Single-branch manifest pinned to LineageOS 18.1 (`lineage-18.1`).
- AOSP remote pinned to `android-11.0.0_r46`.
- Milletwifi device set: device trees, kernel, and vendor repositories.
- LineageOS snippet covering CAF Qualcomm hardware, LineageOS apps, and infra/tools groups.

See [docs/01-architecture.md](docs/01-architecture.md) for the manifest structure.

## Architecture

```
+---------------------+        +--------------------------+        +----------------------+
| repo init -u <this> | -----> | synced source tree       | -----> | breakfast            |
|   -b lineage-18.1   |        | (735+145 projects)       |        | lineage_milletwifi    |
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
| milletwifi / SM-T330 (Tab 4 8.0 Wi-Fi) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` | `arch/arm/configs/lineage_milletwifi_defconfig` | Not documented | eMMC | No — sync not run | No | Not tested |

## Getting started

Requires the `repo` tool and `git`:

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_milletwifi.git -b lineage-18.1
repo sync -j$(nproc)
```

These commands were not executed in this environment (`repo` is not installed). After syncing, extract vendor blobs with `device/samsung/milletwifi/extract-files.sh` and build the `lineage_milletwifi` target per the [Android source build documentation](https://source.android.com/docs/setup/build/building).

## Repository layout

```
android_manifest_milletwifi/
├── default.xml          # main manifest: AOSP/LineageOS projects + milletwifi section
├── snippets/
│   └── lineage.xml      # LineageOS additions: CAF, apps, infra, tools
├── docs/                # project documentation
└── scripts/             # check-docs.sh tooling
```

## Customizing the manifest

Add or pin projects in `default.xml`; keep the milletwifi section at the end. Use `groups=` attributes to control which projects sync for which build variant; `repo sync` honors them via `-g` flags or the default group set.

## Known limitations

- `repo sync` was not executed; the full tree set is large and requires substantial disk space.
- The `private` remote uses SSH (`ssh://git@github.com`); the milletwifi repositories are public on GitHub so HTTPS fetch works without keys.
- Some pinned CAF revisions (`lineage-18.1-caf-*`) may age; sync failures on those projects should be reported upstream to LineageOS.

## Safety and disclaimer

`repo sync` only writes inside the destination directory; it does not touch device hardware. Building and flashing images does — follow the warnings in the device repositories' documentation.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [docs/01-architecture.md](docs/01-architecture.md) | Manifest structure: remotes, revisions, groups, and the milletwifi project set |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_manifest_milletwifi`). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

The manifest XML files carry no license headers; this documentation is provided under Apache-2.0 for consistency with the LineageOS manifest convention. The projects listed in the manifest carry their own licenses.

## Credits

LineageOS for the base manifest structure; the milletwifi device repositories for the device-specific projects.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

ملف manifest لأداة `repo` لبناء LineageOS 18.1 على Samsung Galaxy Tab 4 8.0 Wi-Fi (‏milletwifi‏).

[English](#english)

## نظرة عامة

يحتوي هذا المستودع على ملف manifest لأداة `repo` الذي يصف شجرة مصدر LineageOS 18.1 (أندرويد 11) الكاملة لـ `milletwifi`. يسرد `default.xml` مشاريع AOSP/LineageOS المنبعية وينتهي بقسم milletwifi يسحب أشجار أجهزة Samsung ومستودع نواة milletwifi ومستودعات المورد من `github.com/mohammed-abdelghani`. ويضيف `snippets/lineage.xml` مشاريع LineageOS الخاصة (‏مجموعات عتاد CAF، وتطبيقات LineageOS، والبنية التحتية، والأدوات).

المراجعة الافتراضية هي `refs/heads/lineage-18.1` على الجهاز البعيد `github`.

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: أن ملفي XML يُحلَّلان بنجاح (`python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse(...)'`)، وأعداد المشاريع، والأجهزة البعيدة، وقائمة مشاريع milletwifi.
- لم يتم التحقق من: `repo init`/`repo sync` (‏أداة `repo` غير مثبتة على جهاز التوثيق) وأي بناء. لم يُوصَل عتاد.

## المزايا

- manifest بفرع واحد مثبّت على LineageOS 18.1 (`lineage-18.1`).
- جهاز AOSP البعيد مثبّت على `android-11.0.0_r46`.
- مجموعة أجهزة milletwifi: أشجار الأجهزة والنواة ومستودعات المورد.
- جزء LineageOS يغطي عتاد Qualcomm CAF وتطبيقات LineageOS ومجموعات البنية التحتية/الأدوات.

راجع [docs/01-architecture.md](docs/01-architecture.md) لهيكل الـ manifest.

## المعمارية

```
+---------------------+        +--------------------------+        +----------------------+
| repo init -u <this> | -----> | synced source tree       | -----> | breakfast            |
|   -b lineage-18.1   |        | (735+145 projects)       |        | lineage_milletwifi    |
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
| milletwifi / SM-T330 (‏Tab 4 8.0 Wi-Fi) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` | `arch/arm/configs/lineage_milletwifi_defconfig` | غير موثّق | eMMC | لا — المزامنة لم تُنفَّذ | لا | لم يُختبر |

## البدء السريع

يتطلب الأمر أداة `repo` و`git`:

```bash
repo init -u https://github.com/mohammed-abdelghani/android_manifest_milletwifi.git -b lineage-18.1
repo sync -j$(nproc)
```

لم تُنفَّذ هذه الأوامر في هذه البيئة (`repo` غير مثبتة). وبعد المزامنة، استخرج ملفات المورد عبر `device/samsung/milletwifi/extract-files.sh` وابنِ هدف `lineage_milletwifi` وفق [وثائق بناء مصدر أندرويد](https://source.android.com/docs/setup/build/building).

## هيكل المستودع

```
android_manifest_milletwifi/
├── default.xml          # الـ manifest الرئيسي: مشاريع AOSP/LineageOS + قسم milletwifi
├── snippets/
│   └── lineage.xml      # إضافات LineageOS: ‏CAF، التطبيقات، البنية التحتية، الأدوات
├── docs/                # وثائق المشروع
└── scripts/             # أدوات check-docs.sh
```

## تخصيص الـ manifest

أضف أو ثبّت المشاريع في `default.xml`؛ وأبقِ قسم milletwifi في النهاية. واستخدم سمات `groups=` للتحكم في المشاريع التي تُزامَن لكل متغير بناء؛ فـ `repo sync` يحترمها عبر رايات `-g` أو مجموعة الافتراضي.

## القيود المعروفة

- لم تُنفَّذ `repo sync`؛ فشجرة المشاريع الكاملة كبيرة وتتطلب مساحة قرص كبيرة.
- الجهاز البعيد `private` يستخدم SSH (`ssh://git@github.com`)؛ ومستودعات milletwifi عامة على GitHub لذا يعمل الجلب عبر HTTPS دون مفاتيح.
- بعض مراجعات CAF المثبتة (`lineage-18.1-caf-*`) قد تتقادم؛ فيُبلَّغ عن إخفاقات المزامنة فيها للمنبع LineageOS.

## السلامة وإخلاء المسؤولية

`repo sync` تكتب فقط داخل مجلد الوجهة؛ ولا تمس عتاد الجهاز. أما البناء والفلاش فيمسّان العتاد — اتبع تحذيرات وثائق مستودعات الجهاز.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [docs/01-architecture.md](docs/01-architecture.md) | هيكل الـ manifest: الأجهزة البعيدة والمراجعات والمجموعات ومجموعة مشاريع milletwifi |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_manifest_milletwifi`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) و[SECURITY.md](SECURITY.md).

## الترخيص

ملفات manifest XML بلا ترويسات ترخيص؛ وتُقدَّم هذه الوثائق بموجب Apache-2.0 اتساقًا مع اصطلاح manifest الخاص بـ LineageOS. والمشاريع المدرجة في الـ manifest تحمل تراخيصها الخاصة.

## الاعتمادات

LineageOS لبنية الـ manifest الأساسية؛ ومستودعات أجهزة milletwifi للمشاريع الخاصة بالجهاز.

</div>
