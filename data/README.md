# Test data

- **`large_test_doc.pdf`**: the test document the examples classify (pages 44–1277). It is
  AESP 2320-D-128-711, the Illustrated Parts Catalogue for the British Army's Land Rover
  Defender (TUL/TUM HS) trucks, 3rd edition (2013). It was published by the UK Ministry of
  Defence and released under the Freedom of Information Act (request FOI2016/00702), and it is
  Crown copyright. It is included only as a real-world test document.

- **`large_test_doc_classified/`**: the examples' ground-truth source. It is the reference
  export of the test document produced by v1, the earlier static classifier written for this
  one document type: the chapter and subchapter order, plus per-diagram and per-table data.
  `tools/visualizer/build_groundtruth.py` combines its chapter and subchapter order with the
  PDF's own text to generate `tools/visualizer/static/groundtruth.js`, the per-page ground truth
  that the visualizer's error % tab scores a run against. The export's diagram images (about
  375 MB of PNGs) are not included in the repository.
