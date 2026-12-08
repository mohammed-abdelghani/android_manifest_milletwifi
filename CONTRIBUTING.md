<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contributing — android_manifest_milletwifi

<a id="english"></a>
## English

## How to contribute

Submit changes as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_manifest_milletwifi`), targeting `pe-11`.

## Change guidelines

- Keep `default.xml` well-formed XML; verify with `python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse("default.xml")'` (and the same for each file under `snippets/`).
- Project entries need `path`, `name`, and where applicable `remote`, `revision`, `groups`, `clone-depth`, `copyfile`/`linkfile` children.
- The milletwifi section lives in `snippets/milletwifi.xml`, included last; keep device-tree/kernel/vendor entries together.
- Do not pin projects to untested revisions; prefer upstream Pixel Experience Plus/AOSP branches.

## Commit style

Follow the existing history: short imperative subjects such as `manifest: Pixel Experience Plus for milletwifi`.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## كيفية المساهمة

قدّم التغييرات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_manifest_milletwifi`) مستهدفًا `pe-11`.

## إرشادات التغيير

- حافظ على أن `default.xml` ملف XML سليم البنية؛ تحقق عبر `python3 -c 'import xml.dom.minidom; xml.dom.minidom.parse("default.xml")'` (‏والأمر نفسه لكل ملف تحت `snippets/`).
- تحتاج مدخلات المشاريع إلى `path` و`name` وحيثما ينطبق `remote` و`revision` و`groups` و`clone-depth` وعناصر `copyfile`/`linkfile` الفرعية.
- يوجد قسم milletwifi في `snippets/milletwifi.xml` المُضمَّن أخيرًا؛ أبقِ مدخلات شجرة الجهاز/النواة/المورد معًا.
- لا تثبّت المشاريع على مراجعات غير مختبرة؛ فضّل فروع Pixel Experience Plus/AOSP المنبعية.

## أسلوب الالتزامات

اتبع السجل الحالي: عناوين أمرية قصيرة مثل `manifest: Pixel Experience Plus for milletwifi`.

</div>
