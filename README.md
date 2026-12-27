# NC² License 0.1 Draft

**English** · [简体中文](README.zh-CN.md) · [Download this draft](https://github.com/hs150521/nc2-license/releases/tag/v0.1-draft)

NC² lets people use, modify and share software for noncommercial purposes with attribution. It also allows eligible parties to train models on the software as data, including commercially. It grants no such training rights to Anthropic or others covered by Section 6.

[English license](licenses/0.1-draft/en.md) · [中文许可正文](licenses/0.1-draft/zh-CN.md) · [Sample adoption notice](examples/ADOPTION.en.md)

Both language versions have equal authority. This is the first public draft. The license texts govern if this overview leaves out a condition.

## Why NC² exists

A volunteer maintaining donated laptops should be able to adapt a utility, share a build and acknowledge the sponsor who paid for hosting. A company deploying that same utility to cut operating costs, or a developer incorporating it into a paid app, should seek separate permission.

NC² also separates **using a coding assistant** from **giving its provider material for model training**. A developer can ask a tool to explain a bug without granting the provider permission under this license to train on the session.

These use restrictions mean NC² does not meet the [Open Source Definition](https://opensource.org/osd). If you publish source under NC², describe it as **source-available under a noncommercial license with a model training exception**.

## How common uses are treated

The table assumes the activity needs permission and the user relies on NC². Other legal rights and separate agreements remain in effect.

| Scenario | Result under this draft | Sections |
|---|---|---|
| A public-interest project accepts donations and thanks sponsors | Allowed. Assess any promised advertising or paid custom work separately. | 2 |
| A company deploys a tool internally to reduce business costs | Outside the general grant, even if no copies leave the company. | 2.1, 3.1 |
| A solo developer builds the library into a paid app | Outside the general grant, even before the first sale. | 2.1 |
| A volunteer shares a modified binary for noncommercial use | Allowed with attribution, notices and direct grants for protected changes. Source delivery is optional. | 3 |
| A developer uses a paid coding assistant such as Claude Code for an authorized task | Allowed subject to the processing rules and training settings. | 4, 6 |
| An eligible model developer fine-tunes a commercial model on independently obtained code | Allowed as a data use. The exception does not cover running the program as a scoring tool, a separate evaluation service or a retrieval index. | 5 |
| Anthropic or a party acting on its behalf uses the material for training | No grant for training, preparing training data or running the material as a training tool, even for noncommercial research. | 6 |

For coding tools, check the terms, account settings and what a feedback submission will send. If you know a setting you control will supply material for restricted training, disable it, remove the material or use another method before sending it. A provider cannot turn ordinary tool sessions into training data under NC² by changing the order later.

## How to adopt 0.1 Draft

1. **Check the rights.** Identify the release or commit, the files you can license, the rights holders and any exclusions. Check third-party code, employment or contractor agreements and past contributions.
2. **Publish an adoption notice.** Copy the [English](examples/ADOPTION.en.md) or [Chinese](examples/ADOPTION.zh-CN.md) example into a visible file such as `LICENSE` in your project. Fill in every bracketed field. A link to this repository by itself does not identify what you are licensing.
3. **Keep both texts available.** Retain the commit-pinned links in the example or ship the unmodified [English](https://github.com/hs150521/nc2-license/blob/8914df47cc4bf96b64ef88c2d0653165df26d635/licenses/0.1-draft/en.md) and [Chinese](https://github.com/hs150521/nc2-license/blob/8914df47cc4bf96b64ef88c2d0653165df26d635/licenses/0.1-draft/zh-CN.md) texts. Include the notice with distributed packages and point to it from your README.
4. **Check changes before distribution.** Keep previous notices, identify new changes and obtain the required direct offers for them. A contractor returning a patch does not, by itself, give downstream users rights to that patch.

**A breach automatically terminates the affected grants.** For an ordinary breach, stopping and curing it within 30 days of discovery restores rights on cure. Section 7.4 requires written reinstatement for specified training violations. The 30 days are not a grace period for continued use.

## Using the template

You may copy, publish, adapt and redistribute the license text and sample notices. **If you change the terms, rename the license and identify the changes.** Filling in project details does not change the terms. See [template permission](TEMPLATE-PERMISSION.md). Each software project chooses its own license.

## What would make 1.0 ready?

These are proposed release criteria, not additional license terms.

- Test adoption in a tool, a reusable library and a project with multiple contributors. Include a binary release and an outsourced change.
- Collect examples where readers reach different decisions. Resolve them in the clauses and repeat the same tests in both languages.
- Seek independent legal review of the rights granted, the training restrictions, termination and liability in the intended jurisdictions.
- Publish a release candidate with a change log. Set the versioning and upgrade rules, then freeze both texts and their adoption notices together.

[Open an issue](https://github.com/hs150521/nc2-license/issues/new) with the section number, who is doing what, and the two outcomes you think the text permits. Please use a minimal example without private code.
