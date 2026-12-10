<h2 align="center">
    <br>
    墨斗 Modou — formik (community revival)
    <br>
    Build forms in React, without the tears
</h2>

<p align="center">
  <a href="#why-modou">Why Modou</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#usage">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---

**Why Modou (墨斗)?** The modou is the carpenter's ink marker: pull the line, snap it once, and you get a perfectly straight guide across the wood. A form library does the same for React forms — snap one line and every field falls straight. The name honors the tool's essence.

This is a **community revival** of [formik](https://github.com/jaredpalmer/formik) — the form library for React that takes the pain out of state, validation, and submission, with first-class TypeScript support.

The upstream project has been winding down: the last commit to `main` was November 2025, the last release formik@2.4.9 shipped November 2025, and **139 pull requests** sat unreviewed while 701 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `91475ad` (2025-11-10), preserving full history and the original Apache-2.0 license.
- **Triage**: all 139 open pull requests were reviewed and triaged; same-problem clusters are being merged into the best implementation, security fixes land first (prototype pollution via `__proto__`, unbounded deepmerge recursion), followed by the strong-typing v3 series.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Usage

```bash
npm install modou  # or: formik revival build
```

```jsx
import { useFormik } from 'modou';

const formik = useFormik({
  initialValues: { email: '' },
  validate: values => {
    const errors = {};
    if (!values.email) errors.email = 'Required';
    return errors;
  },
  onSubmit: values => alert(JSON.stringify(values, null, 2)),
});
```

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order. See the triage notes in the repository discussions for how same-problem clusters are merged.

## Acknowledgments

formik was created by [Jared Palmer](https://github.com/jaredpalmer) and shaped by hundreds of contributors. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [Apache License 2.0](LICENSE). Upstream copyright and license are preserved in full.

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->
