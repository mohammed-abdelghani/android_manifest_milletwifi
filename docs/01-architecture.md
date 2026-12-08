<!-- SPDX-License-Identifier: Apache-2.0 -->

# Manifest structure — android_manifest_milletwifi

<a id="english"></a>
## English

## Remotes (`default.xml`)

| Remote | Fetch URL | Pinned revision |
| ------ | --------- | --------------- |
| `aosp-manifest` | `https://android.googlesource.com/platform/manifest` | `refs/heads/android11-release` (via `<include>`) |
| `github` | `https://github.com/` | `refs/heads/main` (default) |
| `device-mirrors` | `https://github.com/` | per-project (`refs/heads/lineage-18.1`) |

The `<default>` element sets `revision="refs/heads/main"`, `remote="github"`, `sync-c="true"`, `sync-j="4"`.

## Includes

- `<include name="default.xml" remote="aosp-manifest" revision="refs/heads/android11-release" />` merges the AOSP platform manifest (Android 11) into this manifest. The included manifest carries its own remotes and project definitions; it resolves at sync time.
- There is no `snippets/` directory on this branch; ROM-specific snippets live on the `lineage-18.1` and `crdroid-11` branches.

## Project groups

`default.xml` itself lists only the milletwifi device set. All platform projects come from the included AOSP manifest.

## Milletwifi section

| Path | Repository | Source |
| ---- | ---------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | device mirror, pinned `lineage-18.1` |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | device mirror, pinned `lineage-18.1` |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | device mirror, pinned `lineage-18.1` |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | device mirror, pinned `lineage-18.1` (IR/bluetooth protocol library used by the device trees) |
| `device/samsung/milletwifi` | `mohammed-abdelghani/android_device_samsung_milletwifi` | this project's fork, `main` |
| `device/samsung/milletwifi-common` | `mohammed-abdelghani/android_device_samsung_milletwifi-common` | this project's fork, `main` |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_milletwifi` | this project's fork, `main` |
| `vendor/samsung/milletwifi` | `mohammed-abdelghani/android_vendor_samsung_milletwifi` | this project's fork, `main` |
| `vendor/samsung/milletwifi-common` | `mohammed-abdelghani/android_vendor_samsung_milletwifi-common` | this project's fork, `main` |

## Sync behavior

`repo init -u <this repo> -b main` checks out the AOSP manifest include plus every listed project at the resolved revisions; `repo sync -j4` (per `sync-j`) fetches them. Projects with `clone-depth="1"` are shallow clones. `copyfile`/`linkfile` elements inside `<project>` create top-level links such as `build/envsetup.sh`.

## Verification performed

`default.xml` was parsed successfully with Python's `xml.dom.minidom`. It contains 9 `<project>` entries plus one `<include>` of the AOSP manifest.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الأجهزة البعيدة (`default.xml`)

| الجهاز البعيد | رابط الجلب | المراجعة المثبتة |
| ------------- | ---------- | --------------- |
| `aosp-manifest` | `https://android.googlesource.com/platform/manifest` | `refs/heads/android11-release` (‏عبر `<include>`) |
| `github` | `https://github.com/` | `refs/heads/main` (‏افتراضي) |
| `device-mirrors` | `https://github.com/` | لكل مشروع (`refs/heads/lineage-18.1`) |

يضبط عنصر `<default>` القيم `revision="refs/heads/main"` و`remote="github"` و`sync-c="true"` و`sync-j="4"`.

## التضمينات

- `<include name="default.xml" remote="aosp-manifest" revision="refs/heads/android11-release" />` يدمج ملف manifest الخاص بـ AOSP (أندرويد 11) في هذا الـ manifest. ويحمل الملف المضمَّن أجهزته وبحوره الخاصة؛ ويُحَل وقت المزامنة.
- لا يوجد مجلد `snippets/` في هذا الفرع؛ وتوجد الأجزاء الخاصة بأنظمة ROM على فرعي `lineage-18.1` و`crdroid-11`.

## مجموعات المشاريع

لا يسرد `default.xml` نفسه سوى مجموعة أجهزة milletwifi. وكل مشاريع المنصة تأتي من ملف manifest المضمَّن الخاص بـ AOSP.

## قسم milletwifi

| المسار | المستودع | المصدر |
| ------ | -------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | مرآة أجهزة، مثبتة على `lineage-18.1` |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | مرآة أجهزة، مثبتة على `lineage-18.1` |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | مرآة أجهزة، مثبتة على `lineage-18.1` |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | مرآة أجهزة، مثبتة على `lineage-18.1` (‏مكتبة بروتوكول IR/بلوتوث تستخدمها أشجار الأجهزة) |
| `device/samsung/milletwifi` | `mohammed-abdelghani/android_device_samsung_milletwifi` | فرع هذا المشروع، `main` |
| `device/samsung/milletwifi-common` | `mohammed-abdelghani/android_device_samsung_milletwifi-common` | فرع هذا المشروع، `main` |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_milletwifi` | فرع هذا المشروع، `main` |
| `vendor/samsung/milletwifi` | `mohammed-abdelghani/android_vendor_samsung_milletwifi` | فرع هذا المشروع، `main` |
| `vendor/samsung/milletwifi-common` | `mohammed-abdelghani/android_vendor_samsung_milletwifi-common` | فرع هذا المشروع، `main` |

## سلوك المزامنة

`repo init -u <this repo> -b main` يهيّئ تضمين manifest الخاص بـ AOSP إضافة إلى كل مشروع مدرج عند المراجعات المحلولة؛ و`repo sync -j4` (‏وفق `sync-j`) يجلبها. المشاريع ذات `clone-depth="1"` استنساخ سطحي. وعناصر `copyfile`/`linkfile` داخل `<project>` تنشئ روابط على المستوى الأعلى مثل `build/envsetup.sh`.

## التحقق المنفَّذ

حُلّ `default.xml` بنجاح عبر `xml.dom.minidom` في Python. ويحتوي على 9 مداخل `<project>` إضافة إلى تضمين `<include>` واحد لملف manifest الخاص بـ AOSP.

</div>
