<h1 align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icon-dark.png"><img src="docs/icon.png" alt="" height="33"></picture>
  Inkling
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/icon-dark-flipped.png"><img src="docs/icon-flipped.png" alt="" height="33"></picture>
</h1>

<p align="center"><b>Hypotheses fuel comprehension of reality.</b></p>

<p align="center">
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/License-Apache%202.0-blue"></a>
  <img alt="Rust 2024" src="https://img.shields.io/badge/Rust-2024-orange?logo=rust">
  <img alt="C++20" src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus">
  <img alt="Python 3.12+" src="https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white">
  <img alt="Test document: 99.35% of pages" src="https://img.shields.io/badge/test%20document-99.35%25-brightgreen">
</p>

<p align="center">
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="examples">Example</a> ·
  <a href="tools/visualizer">Visualizer</a> ·
  <a href="AIUsage.md">AI usage</a>
</p>

**Inkling** is a pure logic PDF-document classification toolkit
to define then concurrently classify and extract a PDF document.
Use it to **define** the hierarchy a type of document follows,
then write **classification** logic to explain how to figure out what page is what,
and finally write **extraction** logic to extract whatever information you seek from each type of page.

Inkling provides a simple Python API to define structure and a C++ API to define heavy classification/extraction integrated with MuPDF.
Which are both bundled with the Rust-based core which systematically infers the type of upcoming pages, queues your classification logic on threads
and finally queues extraction on threads to send extracted data back to the Python front-end.

See a **99.35%** success rate, **19.1s** (64.6 pages/s; 16 threads) runtime, over **1234** pages within [examples](examples) on a real United Kingdom Ministry of Defence (MOD) logistical document.

[![A classifier run replayed step by step in the visualizer](docs/visualizer.gif)](tools/visualizer)

<p align="center"><sub>Pages 44–64 of a real run in the <a href="tools/visualizer">visualizer</a>: an override stream, then two deferrals recovering from wrong guesses.</sub></p>

## Story

Originally around December 2024, inkling was a static, pure C++ classification machine which solely iterated over the [example](data/large_test_doc.pdf) document. It was created in hopes of being awarded a contract with the MOD, although that was short-lived due to immigration restrictions. Instead of accepting defeat on July 9th, 2025, I began on v2 which taught me how to utilize FFI-boundaries to mitigate the memory safety issues within classification logic that plagued v1. Then, I had to solve the problem of concurrency, so v3 was a short experiment in August and October of 2025 to tie the FFI-bound MuPDF-logic to threading orchestrated by a Rust medium. Which led me to a final hurdle: schematic definitions; which was very difficult to do with either C++ or Rust (until reflection came out with C++26, thanks C++ committee), so v4 was a pure Python experiment with definitions and how to make it genuinely intuitive, in December of 2025. Finally, mid December, I began with what is now Inkling, which is far more sophisticated, dynamic, and encompassed all the concepts that I explored with every other version. In total, ~55,000 lines of code:
~17,000 C++, ~14,000 Rust, ~13,500 JS/TS, ~10,000 Python, and ~1,300 CMake, over nearly exactly 2 years of learning brought inkling to its current state.

## How it works

A document type is described in three places:

**1. Structure (Python).** Declare the page types and how they relate:

```python
factory = ObjectFactory("test.hpp")
factory.new().name("chapter").header("chapter.hpp").cpp_class("Chapter").organizational().build()
factory.new().name("subchapter").header("subchapter.hpp").cpp_class("SubChapter").child_of("chapter").organizational().build()
factory.new().name("diagram").header("diagram.hpp").cpp_class("Diagram").child_of("subchapter").pair_to("datatable", 1).build()
factory.new().name("datatable").header("table.hpp").cpp_class("DataTable").child_of("subchapter").pair_to("diagram", 2).build()
```

The builder compiles this into lookup tables for the Rust core and headers for your C++, then builds everything.

**2. Classification and extraction (C++).** Each page type is a class with two methods:
`classify()` answers one yes/no question ("is this page a diagram?"), and `extract()` returns
that page's data as JSON. Both run on MuPDF.

```cpp
class SubChapter : public ObjectWith<TextExtraction> /* <- provides the text extraction API, base with Object */ {
public:
  explicit SubChapter(int page_num, Attached& att) : ObjectWith(page_num, att) {}

  ClassificationResult classify(Attached&) override; // Attached lets you safely access MuPDF resources
  ExtractionResult extract(Attached&) override;

  ClassificationResult evaluate_capability_failures(const std::vector<CapabilityFailure>& failures) override {
    return ClassificationResult::fail(failures.front().reason);
  }

  ClassificationResult contains_valid_subchapter_text(); // a "CHAPTER" heading at the right font size
  ClassificationResult extract_subchapter_num();         // "CHAPTER 2-10-3" -> "2-10-3"

  std::string subchapter_number{"uninitialized"};
};

DEFINE_OBJECT(subchapter, SubChapter); // Creates raw version of classify and extract that the engine calls via the func_map.

ClassificationResult SubChapter::classify(Attached&) {
  UNWRAP(contains_valid_subchapter_text());
  UNWRAP(extract_subchapter_num());

  return ClassificationResult::ok();
}

ExtractionResult SubChapter::extract(Attached&) {
  return ExtractionResult::ok(nlohmann::json{{"subchapter_num", subchapter_number}});
}
```

**3. The engine (Rust).** The core walks the document and decides what each page is:

```mermaid
stateDiagram-v2
    direction LR

    state "Page n" as Page
    state "Page n + 1" as Next
    state "Inference (constraints)" as Inference
    state "Override applies?" as override
    state "Queue classify()" as Classify
    state "Override stream" as OverrideStream

    state "Override result" as Result {
        Skip: Skip (record UNKNOWN)
        InferAs: InferAs (record its type, queue classify())
        ClassifyAs: ClassifyAs (record its type, queue extract())
    }

    Page --> Inference
    Inference --> override
    override --> Result: yes (e.g. a blank page after a chapter)
    override --> Classify: no
    Result --> Next
    Classify --> Next

    Page --> OverrideStream: stream entry condition (e.g. page type "X" was hit)
    OverrideStream --> Next: exit page type "Y" confirmed

    Page --> Deferral: a classify() was rejected
    Deferral --> Next: anchor found, gap backfilled

```

```mermaid
---
title: Committed
---
flowchart LR
    A(["Infer page n<br/>(constraints)"]) --> B{"Override?"}
    A -->|nothing fits| D["Record UNKNOWN,<br/>queue nothing"]
    B -->|Skip| D
    B -->|InferAs| C["Record the type<br/>(InferAs swaps the guess),<br/>queue classify()"]
    B -->|no| C
    D --> E(["Page n + 1"])
    C --> E
    C -.-> F["classify()<br/>on a worker"]
    F -->|confirmed| G["extract()<br/>→ Python"]
    F -->|rejected| H(["Deferral"])
```

```mermaid
---
title: Override stream
---
flowchart LR
    A(["Entry condition met<br/>(e.g. chapter, then blank)"]) --> B{"Exit type?<br/>(e.g. subchapter)"}
    B -->|no| C["Record the next type<br/>in the cycle<br/>(e.g. diagram → datatable),<br/>queue classify()"]
    C -->|next page| B
    B -->|"yes: record it"| D{"Any page<br/>rejected?"}
    D -->|no| E(["Committed"])
    D -->|yes| F(["Deferral"])
```

```mermaid
---
title: Deferral
---
flowchart LR
    A(["classify() rejected"]) --> B["Lock the cursor,<br/>scan from the earliest<br/>rejected page"]
    B --> C{"Anchor?<br/>(e.g. subchapter)"}
    C -->|no| D["Rule the anchor types<br/>out for this page"]
    D -->|next page| C
    C -->|yes| E["Backfill the gap with the<br/>types under the anchor<br/>(e.g. diagram → datatable),<br/>or UNKNOWN if rejected"]
    E --> F(["Committed,<br/>after the anchor"])
    C -->|end of document| G(["Run ends"])
```

```mermaid
---
title: Constraints
---
flowchart LR
    A(["Types not yet rejected<br/>for this page"]) --> B{"Definitive<br/>rule fires?"}
    B -->|"yes (e.g. SecondInPair)"| E(["The guess"])
    B -->|no| C["Hard: remove the impossible<br/>(e.g. IllegalSecondInPair)"]
    C --> D["Soft: score the rest<br/>(e.g. IsNaturalChild)"]
    D -->|highest score| E
    D -->|nothing left| F(["UNKNOWN"])
```

### Why three languages

| Language | Job                                      | Why                                                                                                    |
| -------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Python   | Define structure, build, receive results | Reflection makes the definitions short and readable; also allows extracted data to be exported easily. |
| C++      | Classification and extraction (lib)      | Allows integration with MuPDF at the lowest-level possible                                             |
| Rust     | The engine                               | Memory-safety as well as safe parallelism around the C++ calls                                         |

More extensive information (constraint tiers, deferral, the page cursor, threading) is in
[docs/architecture.md](docs/architecture.md).

Note that all three parts are modular, in other words, a different frontend can be written, or a different lib API (i.e a pure Python lib API that uses pymupdf)

## Repository layout

| Path                                            | What it is                                                                  |
| ----------------------------------------------- | --------------------------------------------------------------------------- |
| [pdf_classifier_core/](pdf_classifier_core)     | The engine (Rust): inference, constraints, deferral, thread pool            |
| [pdf_classifier_macros/](pdf_classifier_macros) | Rust macros that generate the constraint enums                              |
| [pdf_classifier_ffi/](pdf_classifier_ffi)       | The C++ bridge between the engine and your classes                          |
| [pdf_classifier_lib/](pdf_classifier_lib)       | The C++ library your page types are written with                            |
| [pdf_classifier_build/](pdf_classifier_build)   | The Python package: structure definitions, build, result stream             |
| [examples/](examples)                           | The example project: four page types, and `main.py` to run it               |
| [data/](data)                                   | The example document and v1's reference export of it                        |
| [tools/](tools)                                 | The visualizer, and colordoc, which tests the engine on generated documents |
| [docs/](docs)                                   | The architecture reference and design notes                                 |

## License

Inkling's own code is licensed under [Apache 2.0](LICENSE). Two things in or around it are not:

- **MuPDF** is downloaded at build time and linked into the classifier. It is licensed under the
  [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) (Artifex also sells commercial licenses), so
  if you distribute a built classifier, or offer it as a network service, those terms apply too.
- **The example document** is Crown copyright, released by the MOD under the Freedom of Information Act.
  It is included only as a test document; see [data/README.md](data/README.md).

## Results

Measured on the example document, pages 44–1277 (1,234 pages), against a per-page ground truth.
The ground truth ([groundtruth.js](tools/visualizer/static/groundtruth.js)) is generated by
[build_groundtruth.py](tools/visualizer/build_groundtruth.py) from v1's reference export of the same
document ([data/](data)) and the PDF's own text.

| What's scored                  | Correct                    |
| ------------------------------ | -------------------------- |
| The engine's final decisions   | **99.35%** (1,226 / 1,234) |
| The results streamed to Python | **98.62%** (1,217 / 1,234) |

Speed, with the Rust core built in release mode and logging at `warn`, one run per row, on a
Ryzen 7 7800X3D (8 cores, 16 threads):

| Workers | Time    | Pages/s |
| ------- | ------- | ------- |
| 1       | 196.5 s | 6.3     |
| 2       | 82.8 s  | 14.9    |
| 4       | 45.3 s  | 27.2    |
| 8       | 26.5 s  | 46.5    |
| 16      | 19.1 s  | 64.6    |

On five randomly generated [colordoc](tools/colordoc) documents (seeds 1–5, 744 pages), every page was
correct, including through 99 deferrals and 39 override streams.

### Known limitations

- **2 pages have no readable text**, so no classifier can recognise them.
- **About 6 parts-list pages are misplaced by deferral.** Backfill alternates the diagram/table pair
  from the start of the gap without checking the page before it, so a pair can come out of step.
  Which pages are affected varies from run to run with thread timing.
- **Streamed results can be stale.** A page's data is streamed as soon as its `classify()` is
  confirmed. If a later deferral changes that page's decision, the old result has already been sent.
  This is why the streamed score is lower than the decisions score.
- **Measured on one real document type.** [colordoc](tools/colordoc) also runs the engine on randomly
  generated documents with the same structure, where every page is a solid colour. Classifying a
  colour can't go wrong, so any wrong page there is an engine bug.

## Getting started

Requirements:

- Python 3.12.6+ (CMake 4.2 comes with the Python package, so it doesn't need installing separately)
- Rust 1.85+ (edition 2024)
- A C++20 compiler: MSVC on Windows, GCC on Linux
- Git (MuPDF 1.26.12 is downloaded at build time)

```bash
git clone https://github.com/ajoshi40k/inkling
cd inkling
pip install -e pdf_classifier_build
python examples/main.py
```

`main.py` builds everything, runs the classifier over the example document, and writes each page's
type to `data.txt`. The first run compiles MuPDF from source, which takes a while; later runs only
rebuild what changed.

`main.py` builds the Rust core in debug mode by default, which is slower than the times above. For a
release build, set `build.in_debug = False` before calling `build.build()`.

To step through a run page by page, see the [visualizer](tools/visualizer).

## AI Usage

This project evolved alongside the exponential evolution of AI, therefore usage of LLMs in this project changed overtime.
Early commits relied upon AI as a "rubber-duckie" rather than a 'code-generator', but this changed with the need for tooling to debug & visualize.
There are two document-types which justify AI in this repo: [AILog](AILog.md) and [AIUsage](AIUsage.md).
The latter can be found in any subproject that used AI differently than the root [AIUsage](AIUsage.md).
[Core](pdf_classifier_core) used AI as an assistant and to mass-implement boilerplate (notably, tracing), whereas [tools](tools) is entirely AI-written.
