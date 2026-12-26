<p align="center">
  <a href="https://layout-lark.github.io/laylark/en/">
    <img alt="Laylark" src="https://raw.githubusercontent.com/layout-lark/.github/main/profile/laylark-logo-transparent.png" width="128">
  </a>
</p>

<h1 align="center">Laylark</h1>

<p align="center">
  <strong>A deterministic layout language for analog and mixed-signal ICs.</strong><br>
  A restricted Python-syntax language for describing how layouts are made—with exact rational geometry, strict grid checks, local negative layers, and offline-checkable design intent.
</p>

<p align="center">
  <a href="https://layout-lark.github.io/laylark/en/">Website</a> ·
  <a href="https://layout-lark.github.io/laylark/en/language.html">Language Tour</a> ·
  <a href="https://layout-lark.github.io/laylark/spec/index.html">Specification 0.2</a> ·
  <a href="https://layout-lark.github.io/laylark/en/gallery.html">Cases &amp; Gallery</a> ·
  <a href="https://layout-lark.github.io/laylark/viewer/index.html?lang=en">Web Viewer</a> ·
  <a href="https://layout-lark.github.io/laylark/en/tools.html">Tools</a> ·
  <a href="https://layout-lark.github.io/laylark/en/agents.html">For AI Agents</a>
</p>

---

**Laylark** is a restricted programming language (a modified Starlark dialect with Python syntax) for describing how analog and mixed-signal integrated circuit layouts are constructed. It runs in its own sandboxed, deterministic interpreter with exact `int` and rational `num` arithmetic (no `float`), strict `GRID` checks on every placement, order-independent local negative layers (`L.neg`), zero constraint solver, and opt-in process interfaces, SPICE/Spectre netlists, connectivity rules, and 11 normative assertions.

Explore the [project website](https://layout-lark.github.io/laylark/en/) for the authoritative [Laylark 0.2 specification](https://layout-lark.github.io/laylark/spec/index.html) (with [130 error codes](https://layout-lark.github.io/laylark/spec/20-errors.html) and read-only [`laylark_builtins.pyi`](https://layout-lark.github.io/laylark/spec/builtins.html)), interactive [open-PDK cases](https://layout-lark.github.io/laylark/en/gallery.html), the [WebAssembly viewer](https://layout-lark.github.io/laylark/viewer/index.html?lang=en), [CLI and Desktop Viewer documentation](https://layout-lark.github.io/laylark/en/tools.html), and [guides for AI agents](https://layout-lark.github.io/laylark/en/agents.html) ([`llms.txt`](https://layout-lark.github.io/laylark/llms.txt)).

## At a glance

One process-independent cell written against the abstract `OpenCmos` interface generates DRC-clean layouts and satisfies all 8 physical and electrical assertions unchanged across both **SKY130** (130 nm) and **GF180MCU** (180 nm):

```python
from __future__ import laylark_0_2

load("cmos.lyk", "OpenCmos")

@cell(name="inv_stage", tech=OpenCmos)
def INV_STAGE(wn: num = 1.0, wp: num = 1.6, nf: int = 4) -> Structure:
    t: OpenCmos = tech()
    r1, r2 = t.metal_rules(t.l_m1), t.metal_rules(t.l_m2)
    w1, s1, w2 = r1["w"], r1["s"], r2["w"]

    nm = t.NMOS(wn, t.gate_l_min, nf=nf, gate="t")
    pm = t.PMOS(wp, t.gate_l_min, nf=nf, gate="b")

    hn = place(nm, netmap={"g": "IN", "d": "OUT", "s": "VSS"})
    nb, pb = hn.bbox(), pm.bbox()
    cgap: num = ceil(max(t.imp_s, t.diff_s, 2 * s1 + max(w1, w2)), GRID)
    hp = place(pm, x=floor(nb.cx - pb.cx, GRID), y=ceil(nb.y1 + cgap - pb.y0, GRID),
               netmap={"g": "IN", "d": "OUT", "s": "VDD"})

    # Read back placed n-well to join PMOS and tap wells, route M1/M2, declare ports...
    place(region(t.l_nwell).bbox(), layer=t.l_nwell)
    ...
    for net in ("IN", "OUT", "VDD", "VSS"):
        assert_connected(net, expect=1, name="conn_" + net)
    assert_isolated(expect=4, name="no_shorts")
    assert_space(t.l_m1, s1, name="m1_space")
    assert_width(t.l_m2, w2, name="m2_width")
    assert_area(t.l_m2, min_area=r2["area"], name="m2_area")
```

Open the complete cross-PDK inverter in the Web Viewer:
[SKY130 (130 nm) →](https://layout-lark.github.io/laylark/viewer/index.html?case=inv-sky&lang=en) ·
[GF180MCU (180 nm) →](https://layout-lark.github.io/laylark/viewer/index.html?case=inv-gf&lang=en) ·
[Dual-Process 5T-OTA (25 assertions) →](https://layout-lark.github.io/laylark/viewer/index.html?case=opdk-ota2-sky&lang=en)

## Highlights & Toolkit

| Area | Highlights |
| --- | --- |
| **Laylark 0.2 Specification** | Authoritative English specification (Chapters 0–21, Appendices A–I, 130 error codes, prelude MD5 `7095291bba5ab78d7a3f0021c7bbeb1b`) and read-only [`laylark_builtins.pyi`](https://layout-lark.github.io/laylark/spec/builtins.html). |
| **Exact Geometry & Determinism** | Closed sandbox with exact `int` / rational `num` arithmetic, strict `GRID` checks, immutable shapes, order-independent `L.neg`, bounded-memory streaming GDSII output, and Virtual Flatten. |
| **Design-Intent Assertions** | 11 normative assertion categories (`assert_connected`, `assert_isolated`, `assert_width`, `assert_space`, `assert_area`, symmetry, matching, and more) with 4-state results, explicit waivers, and offline E.4.2 replay from `layout.gds` + `check-evidence.json`. |
| **Rust CLI & Headless Rendering** | Single-binary toolchain (`laylark check`, `build`, `assert`, `render` PNG/SVG, `fmt`, `diag`, `compare`, `serve`, `lsp`, `import`, `deliver`) with structured `--json` output for CI and AI agents. |
| **Desktop & Web Viewers** | Standalone Tauri 2 Desktop Viewer (streaming 4K HiDPI single-canvas RGBA, persistent disk index cache, snapping ruler, layer search, Display Filter, OS file associations) and zero-install WebAssembly browser viewer. |

## Public Repositories

| Repository | Description |
| --- | --- |
| [`laylark`](https://github.com/layout-lark/laylark) | Laylark 0.2 language specification, official brand logo written in Laylark 0.2 (`brand/laylark-logo.lyk`), static website with online specification reader and interactive WebAssembly viewer, and release packages. |

## Open Licenses

- **Code, brand sources, and website:** [MIT License](https://github.com/layout-lark/laylark/blob/main/LICENSE)
- **Language specification (`docs/spec/`):** [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://github.com/layout-lark/laylark/blob/main/docs/spec/LICENSE)
