<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Ida Bagus Gde Dimas Sutha Maha: machine learning security, steganalysis" src="./assets/header-light.svg" width="100%">
</picture>

Informatics undergraduate at Institut Teknologi Sepuluh Nopember (ITS), Indonesia.
I study how machine learning models fail in security settings, mostly by looking for data hidden in images.

[Website](ISI_LINK) · [Email](mailto:ISI_EMAIL) · [CV](ISI_LINK)

## Research

**Does a hidden-data detector still work when the X-ray view changes?** (ongoing)

A detector learns to spot hidden data in chest X-rays taken from one direction. I test it on X-rays taken from the other.

```mermaid
flowchart LR
    A[Clean X-rays] --> C[Train on view A]
    B[X-rays with hidden data] --> C
    C --> D[Test on view A]
    C --> E[Test on view B]
    D --> F{Same accuracy?}
    E --> F
```

<details>
<summary>What is steganalysis?</summary>
<br>

Steganography hides a message inside an ordinary file, such as a photo. Steganalysis is the other side: deciding whether a file carries a hidden message. The banner above does the same trick. Watch the pixels for a few seconds.

</details>

## Security

| | |
|---|---|
| **[CVE-2026-26007](https://www.cve.org/CVERecord?id=CVE-2026-26007)** | Missing subgroup validation on binary elliptic curves in the Python `cryptography` library. [Write-up](ISI_LINK_ARTIKEL_HCS) |
| **CTF challenges** | I write cryptography and binary exploitation problems, including *Mirror Image* and *axernates-number*. |

## Tools

`Python` `C++` `R` `Linux` `Docker`

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sakuya133/Sakuya133/output/pacman-contribution-graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Sakuya133/Sakuya133/output/pacman-contribution-graph.svg">
  <img alt="Pac-Man eating my contribution graph" src="https://raw.githubusercontent.com/Sakuya133/Sakuya133/output/pacman-contribution-graph.svg">
</picture>
