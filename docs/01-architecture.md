<!-- SPDX-License-Identifier: Apache-2.0 -->

# Manifest structure — android_manifest_milletwifi

<a id="english"></a>
## English

## Remotes (`default.xml`)

| Remote | Fetch URL | Review | Pinned revision |
| ------ | --------- | ------ | --------------- |
| `github` | `https://github.com/` | `review.lineageos.org` | default branch |
| `private` | `ssh://git@github.com` | — | default branch |
| `aosp` | `https://android.googlesource.com` | `android-review.googlesource.com` | `refs/tags/android-11.0.0_r46` |

The `<default>` element sets `revision="refs/heads/lineage-18.1"`, `remote="github"`, `sync-c="true"`, `sync-j="4"`.

## Includes and hooks

- `<include name="snippets/lineage.xml" />` merges the LineageOS snippet into the manifest.
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` enables the upstream pre-upload hooks.

## Project groups

`default.xml` mixes AOSP projects (`remote="aosp"`), LineageOS GitHub mirrors (`name="LineageOS/..."` or `device/lineage/...`), and Qualcomm CAF groups (`groups="qcom*"`, revisions like `lineage-18.1-caf-msm8953`). `snippets/lineage.xml` adds LineageOS apps, CAF hardware, infrastructure (`lineage/*` on `revision="main"`), and tools.

## Milletwifi section

The last block of `default.xml` pulls the device set:

| Path | Repository | Source |
| ---- | ---------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | LineageOS GitHub |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | LineageOS GitHub |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | LineageOS GitHub |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | LineageOS GitHub (IR/bluetooth protocol library used by the device trees) |
| `device/samsung/milletwifi` | `mohammed-abdelghani/android_device_samsung_milletwifi` | this project's fork |
| `device/samsung/milletwifi-common` | `mohammed-abdelghani/android_device_samsung_milletwifi-common` | this project's fork |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_milletwifi` | this project's fork |
| `vendor/samsung/milletwifi` | `mohammed-abdelghani/android_vendor_samsung_milletwifi` | this project's fork |
| `vendor/samsung/milletwifi-common` | `mohammed-abdelghani/android_vendor_samsung_milletwifi-common` | this project's fork |

## Sync behavior

`repo init -u <this repo> -b lineage-18.1` checks out every project at the manifest's resolved revisions; `repo sync -j4` (per `sync-j`) fetches them. Projects with `clone-depth="1"` are shallow clones. `copyfile`/`linkfile` elements inside `<project>` create top-level links such as `build/envsetup.sh`.

## Verification performed

Both XML files were parsed successfully with Python's `xml.dom.minidom`. Project counts: `default.xml` contains 735 `<project>` entries and `snippets/lineage.xml` contains 145.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الأجهزة البعيدة (`default.xml`)

| الجهاز البعيد | رابط الجلب | المراجعة | المراجعة المثبتة |
| ------------- | ---------- | -------- | --------------- |
| `github` | `https://github.com/` | `review.lineageos.org` | الفرع الافتراضي |
| `private` | `ssh://git@github.com` | — | الفرع الافتراضي |
| `aosp` | `https://android.googlesource.com` | `android-review.googlesource.com` | `refs/tags/android-11.0.0_r46` |

يضبط عنصر `<default>` القيم `revision="refs/heads/lineage-18.1"` و`remote="github"` و`sync-c="true"` و`sync-j="4"`.

## التضمينات والخطافات

- `<include name="snippets/lineage.xml" />` يدمج جزء LineageOS في الـ manifest.
- `<repo-hooks in-project="platform/tools/repohooks" enabled-list="pre-upload" />` يفعّل خطافات pre-upload المنبعية.

## مجموعات المشاريع

يمزج `default.xml` مشاريع AOSP (`remote="aosp"`) ومرآة LineageOS على GitHub (`name="LineageOS/..."` أو `device/lineage/...`) ومجموعات Qualcomm CAF (`groups="qcom*"`، بمراجعات مثل `lineage-18.1-caf-msm8953`). ويضيف `snippets/lineage.xml` تطبيقات LineageOS وعتاد CAF والبنية التحتية (`lineage/*` على `revision="main"`) والأدوات.

## قسم milletwifi

يسحب آخر كتلة في `default.xml` مجموعة الأجهزة:

| المسار | المستودع | المصدر |
| ------ | -------- | ------ |
| `device/samsung/msm8226-common` | `LineageOS/android_device_samsung_msm8226-common` | LineageOS GitHub |
| `device/samsung/qcom-common` | `LineageOS/android_device_samsung_qcom-common` | LineageOS GitHub |
| `hardware/samsung` | `LineageOS/android_hardware_samsung` | LineageOS GitHub |
| `hardware/sony/timekeep` | `LineageOS/android_hardware_sony_timekeep` | LineageOS GitHub (‏مكتبة بروتوكول IR/بلوتوث يستخدمها أشجار الأجهزة) |
| `device/samsung/milletwifi` | `mohammed-abdelghani/android_device_samsung_milletwifi` | فرع هذا المشروع |
| `device/samsung/milletwifi-common` | `mohammed-abdelghani/android_device_samsung_milletwifi-common` | فرع هذا المشروع |
| `kernel` | `mohammed-abdelghani/android_kernel_samsung_milletwifi` | فرع هذا المشروع |
| `vendor/samsung/milletwifi` | `mohammed-abdelghani/android_vendor_samsung_milletwifi` | فرع هذا المشروع |
| `vendor/samsung/milletwifi-common` | `mohammed-abdelghani/android_vendor_samsung_milletwifi-common` | فرع هذا المشروع |

## سلوك المزامنة

`repo init -u <this repo> -b lineage-18.1` يهيّئ كل مشروع عند المراجعات المحلولة في الـ manifest؛ و`repo sync -j4` (‏وفق `sync-j`) يجلبها. المشاريع ذات `clone-depth="1"` استنساخ سطحي. وعناصر `copyfile`/`linkfile` داخل `<project>` تنشئ روابط على المستوى الأعلى مثل `build/envsetup.sh`.

## التحقق المنفَّذ

حُلّ ملفا XML بنجاح عبر `xml.dom.minidom` في Python. أعداد المشاريع: يحتوي `default.xml` على 735 مدخل `<project>` و`snippets/lineage.xml` على 145.

</div>
