# Exhibit register · PY Ta 641

[Decision](../../observations/LINB-OBS-2027-001-the-missing-third-leg.md) · [Hearing record](HEARING.md) · [Machine-readable decisions](decisions.csv)

## Order of disclosure

1. [Isolated marks](Mark-Trial.pdf) in shuffled order. The four crops retain their relative scale and orientation.
2. [Context](Mark-Context.pdf) with positions labelled C, D, B, A from left to right. The photograph shows the first entry, not the entire tablet.
3. [Conventional key](Mark-Key.pdf) made before scoring. This is the comparison key used in the exchange. It cannot independently validate a phonetic assignment.

The decision and transcript disclose the answers. For a new reader, supply the first sheet separately and save the rule and answers before releasing the next sheet. Readers who have seen the answers need unseen examples for a fresh test.

## Source and verification

The image in the second and third sheets comes from the [University of Cambridge, Faculty of Classics](https://www.classics.cam.ac.uk/sites/default/files/process.pdf), process.pdf, PDF page 5, detail of the tripod tablet. The source copy supplied by Sean contains an 1180 × 187 pixel JPEG. The embedded JPEG in both sheets matched the source JPEG byte for byte.

The 2000 × 1124 display photograph supplied by Sean, NAM-Pylos-of-Nestor-2026-38-1.webp, bears the Ancient-Greece.org credit. Its yellow labels supply the comparison readings. The original observation is preserved in the filename “ke upper has 3 legs lower is closer to de.webp”. The marked panel and the Cambridge image are separate sources. The original source files remain outside this public deposit.

Coordinates use pixels from the upper left, x to the right and y down. Extract the JPEG with pdfimages, decode it without enhancement and take the rectangles in decisions.csv. Compare the results to the four images embedded in the first sheet. All four comparisons returned zero differing pixels using ImageMagick absolute error. The method checks crop identity only. It cannot recover depth or strokes lost through lighting and resolution. The shuffled order survives, but no random seed was retained.

## SHA-256 checksums

~~~
4519b8f9545ff52a2a58b4a8aff525f8e750304f90a001d4cee0f3f04c6d6b9c  Mark-Context.pdf
831b9b60beed5b97fc04eaf820595c1d7f90ca3d42afb40752e11acfe3734b2f  Mark-Key.pdf
7c590545f27f6f6a0799dbc963ab1ec5c87b699fa6833cf555700884d7c2fb8c  Mark-Trial.pdf
5032ab334a3a35c97ade38579bae64a48ce08b8446d252ea1c795c301b1d58b3  decisions.csv
eb38983d5073e69f4e06709ede707d2f54eb1024cd5f77a9569c4f97db1e3615  Cambridge-embedded.jpg
32c33fa242de9738e2d85f2bd7dcca6863a46d715b5bfa3652a23d4b38acc552  process.pdf
ababe4a8ff284688b8d4dedfc3a3fbc9ef6f5c28aeec3e76d1caf63e635a6f32  NAM-Pylos-of-Nestor-2026-38-1.webp
e0a65718f0fe4ebec6e1415924ee72c0d48003d9619921ec8c7cdbb07538d7e1  ke upper has 3 legs lower is closer to de.webp
~~~
