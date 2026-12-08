<!-- SPDX-License-Identifier: Apache-2.0 -->

# Manifest structure — android_manifest_milletwifi

<a id="english"></a>
## English

## Remotes (`default.xml`)

| Remote | Fetch URL | Review | Pinned revision |
| ------ | --------- | ------ | --------------- |
| `github` | `..` (relative to this repository) | `review.lineageos.org` | `refs/heads/lineage-18.1` (default) |
| `private` | `ssh://git@github.com` | — | default branch |
| `aosp` | `https://android.googlesource.com` | `android-review.googlesource.com` | `refs/tags/android-11.0.0_r46` |
| `crdroid` | `https://github.com/` | — | `refs/heads/11.0` |
| `crdroid-gitlab` | `https://gitlab.com/` | — | `refs/heads/11.0` |
| `los` | `https://github.com/` | — | per-project (`refs/heads/lineage-18.1`) |

The `<default>` element sets `revision="refs/heads/lineage-18.1"`, `remote="github"`, `sync-c="true"`, `sync-j="4"` — this mirrors the upstream crDroid 11.0 manifest convention. The relative `github` fetch (`..`) resolves against this repository's own URL, so project names without an org prefix map to `github.com/mohammed-abdelghani/`.

## Includes and hooks

- `<include name="snippets/crdroid.xml" />` merges the crDroid platform overrides.
- `<include name="snippets/lineage.xml" />` merges the LineageOS 18.1 base additions (crDroid 11 builds on the LineageOS 18.1 tree).
- `<include name="snippets/milletwifi.xml" />` merges the milletwifi device set (added by this project).
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` enables the upstream pre-upload hooks.

## Project groups

`default.xml` mixes AOSP projects (`remote="aosp"`), crDroid GitHub/GitLab repositories (`remote="crdroid"`/`crdroid-gitlab"`, `name="crdroidandroid/..."`), LineageOS mirror projects left in place from the upstream manifest, and Qualcomm CAF groups. `snippets/crdroid.xml` and `snippets/lineage.xml` override or extend platform paths; `snippets/milletwifi.xml` adds the device set.

## Milletwifi section (`snippets/milletwifi.xml`)

| Path | Repository | Source |
| ---- | ---------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | LineageOS GitHub mirror, pinned `lineage-18.1` |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | LineageOS GitHub mirror, pinned `lineage-18.1` |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | LineageOS GitHub mirror, pinned `lineage-18.1` |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | LineageOS GitHub mirror, pinned `lineage-18.1` (IR/bluetooth protocol library used by the device trees) |
| `device/samsung/milletwifi` | `android_device_samsung_milletwifi` | this project's fork, `crdroid-11` |
| `device/samsung/milletwifi-common` | `android_device_samsung_milletwifi-common` | this project's fork, `crdroid-11` |
| `kernel` | `android_kernel_samsung_milletwifi` | this project's fork, `crdroid-11` |
| `vendor/samsung/milletwifi` | `android_vendor_samsung_milletwifi` | this project's fork, `crdroid-11` |
| `vendor/samsung/milletwifi-common` | `android_vendor_samsung_milletwifi-common` | this project's fork, `crdroid-11` |

## Sync behavior

`repo init -u <this repo> -b crdroid-11` checks out every project at the manifest's resolved revisions; `repo sync -j4` (per `sync-j`) fetches them. Projects with `clone-depth="1"` are shallow clones. `copyfile`/`linkfile` elements inside `<project>` create top-level links such as `build/envsetup.sh`.

## Verification performed

All four XML files were parsed successfully with Python's `xml.dom.minidom`. Project counts: `default.xml` contains 725 `<project>` entries, `snippets/crdroid.xml` 104, `snippets/lineage.xml` 145, and `snippets/milletwifi.xml` 9.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الأجهزة البعيدة (`default.xml`)

| الجهاز البعيد | رابط الجلب | المراجعة المثبتة |
| ------------- | ---------- | --------------- |
| `github` | `..` (‏نسبي إلى هذا المستودع) | `refs/heads/lineage-18.1` (‏افتراضي) |
| `private` | `ssh://git@github.com` | الفرع الافتراضي |
| `aosp` | `https://android.googlesource.com` | `refs/tags/android-11.0.0_r46` |
| `crdroid` | `https://github.com/` | `refs/heads/11.0` |
| `crdroid-gitlab` | `https://gitlab.com/` | `refs/heads/11.0` |
| `los` | `https://github.com/` | لكل مشروع (`refs/heads/lineage-18.1`) |

يضبط عنصر `<default>` القيم `revision="refs/heads/lineage-18.1"` و`remote="github"` و`sync-c="true"` و`sync-j="4"` — وهذا يعكس اصطلاح manifest الخاص بـ crDroid 11.0 في المنبع. ويُحَل جلب `github` النسبي (`..`) بالنسبة إلى رابط هذا المستودع نفسه، لذا تُحَل أسماء المشاريع بلا بادئة org إلى `github.com/mohammed-abdelghani/`.

## التضمينات والخطافات

- `<include name="snippets/crdroid.xml" />` يدمج تجاوزات منصة crDroid.
- `<include name="snippets/lineage.xml" />` يدمج إضافات قاعدة LineageOS 18.1 (‏فبناء crDroid 11 يقوم على شجرة LineageOS 18.1).
- `<include name="snippets/milletwifi.xml" />` يدمج مجموعة أجهزة milletwifi (‏أضافها هذا المشروع).
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` يفعّل خطافات pre-upload المنبعية.

## مجموعات المشاريع

يمزج `default.xml` مشاريع AOSP (`remote="aosp"`) ومستودعات crDroid على GitHub/GitLab (`remote="crdroid"`/`crdroid-gitlab"`، `name="crdroidandroid/..."`) ومشاريع مرايا LineageOS المتبقية من manifest المنبع ومجموعات Qualcomm CAF. وتتجاوز `snippets/crdroid.xml` و`snippets/lineage.xml` مسارات المنصة أو توسّعها؛ وتضيف `snippets/milletwifi.xml` مجموعة الأجهزة.

## قسم milletwifi (`snippets/milletwifi.xml`)

| المسار | المستودع | المصدر |
| ------ | -------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | مرآة LineageOS على GitHub، مثبتة على `lineage-18.1` |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | مرآة LineageOS على GitHub، مثبتة على `lineage-18.1` |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | مرآة LineageOS على GitHub، مثبتة على `lineage-18.1` |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | مرآة LineageOS على GitHub، مثبتة على `lineage-18.1` (‏مكتبة بروتوكول IR/بلوتوث تستخدمها أشجار الأجهزة) |
| `device/samsung/milletwifi` | `android_device_samsung_milletwifi` | فرع هذا المشروع، `crdroid-11` |
| `device/samsung/milletwifi-common` | `android_device_samsung_milletwifi-common` | فرع هذا المشروع، `crdroid-11` |
| `kernel` | `android_kernel_samsung_milletwifi` | فرع هذا المشروع، `crdroid-11` |
| `vendor/samsung/milletwifi` | `android_vendor_samsung_milletwifi` | فرع هذا المشروع، `crdroid-11` |
| `vendor/samsung/milletwifi-common` | `android_vendor_samsung_milletwifi-common` | فرع هذا المشروع، `crdroid-11` |

## سلوك المزامنة

`repo init -u <this repo> -b crdroid-11` يهيّئ كل مشروع عند المراجعات المحلولة في الـ manifest؛ و`repo sync -j4` (‏وفق `sync-j`) يجلبها. المشاريع ذات `clone-depth="1"` استنساخ سطحي. وعناصر `copyfile`/`linkfile` داخل `<project>` تنشئ روابط على المستوى الأعلى مثل `build/envsetup.sh`.

## التحقق المنفَّذ

حُلّت ملفات XML الأربعة بنجاح عبر `xml.dom.minidom` في Python. أعداد المشاريع: يحتوي `default.xml` على 725 مدخل `<project>`، و`snippets/crdroid.xml` على 104، و`snippets/lineage.xml` على 145، و`snippets/milletwifi.xml` على 9.

</div>
