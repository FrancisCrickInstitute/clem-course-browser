[![medRxiv](https://img.shields.io/badge/medRxiv-2025.08.29.25334660-blue)](https://doi.org/10.1101/2025.08.29.25334660)

# CLEM course browser

This repository contains a [MoBIE](https://github.com/mobie/mobie) project for the CLEM image analysis course.
It is a subset of the [BiopsyBrowser](https://github.com/FrancisCrickInstitute/biopsy-browser): the serial block-face SEM (SBF-SEM) and CD16 confocal images of two human kidney biopsies, `EM04652_02` and `EM04654`, all aligned to the resin X-ray HiTT image of the same slice.
For details of how the data was acquired and aligned, see [A nanopathology pipeline for clinical research across scales using human tissue](https://www.medrxiv.org/content/10.1101/2025.08.29.25334660v1).

## Opening the project

In Fiji, with the MoBIE update site enabled, run `Plugins > MoBIE > Open > Open MoBIE Project...` and enter

```
https://github.com/FrancisCrickInstitute/clem-course-browser
```

MoBIE reads the project metadata from this repository and streams the image data from the BioImage Archive.
Each dataset opens on a view that overlays all its aligned images on the resin HiTT.

## What's included

| Dataset | Slice | Resin HiTT | SBF-SEM | CD16 confocal | Bookmarks |
| --- | --- | --- | --- | --- | --- |
| `EM04652_02` | `slice015` | reference | G0, G1 | side1 (H33342, AF647); side2 crops of glomeruli and peritubular capillaries | 26 blood cells |
| `EM04654` | `slice011` | reference | G0, G1, and a blood cell mask for each | side1 and side2 (H33342, AF647) | 117 blood cells |

H33342 is the nuclear stain and AF647 the CD16 antibody label.
Only these two slices have SBF-SEM data.
The other CD16 slices in the BiopsyBrowser, the hydrated HiTT, autofluorescence and the segmentations aren't included here.

The views are grouped in MoBIE's menu:

- `01_Aligned_data`: all images of the slice overlaid.
- `02_Blood_cells`: bookmarks of individual blood cells in glomeruli (`Glom_BC_*`) and peritubular capillaries (`PTC_BC_*`, `PTCs_BC_*`).
- `03_ResinHiTT`, `04_SBFSEM`, `05_CD16_confocal`: each image on its own, in resin HiTT coordinates.

### How the images are aligned

The images reach resin HiTT coordinates in one of two ways, which matters if you open the OME-Zarrs directly, for example in Python or napari, instead of in MoBIE:

- **Resampled (thin-plate spline):** the full-slice CD16 images (`*-to_resinHiTT_TPS`) were warped and saved as new OME-Zarrs. They're already in resin HiTT coordinates.
- **Affine in view:** the SBF-SEM images, the SBF-SEM blood cell masks and the `EM04652_02` side2 crops are stored in their original coordinates. MoBIE applies an affine transform, defined in the `sourceTransforms` of the `*-to_resinHiTT` views in `dataset.json`. To overlay them outside MoBIE, apply that affine yourself.

## Data storage

The MoBIE project lives in the folder `data`, following the [MoBIE project specification](https://mobie.github.io/specs/mobie_spec.html):

- `data/project.json`: lists the datasets in the project and the default dataset.
- `data/<dataset>/dataset.json`: the sources (images) and views of one dataset.
- `data/<dataset>/images`: local image data, if any. The image data isn't under version control; it's stored as OME-Zarr in the BioImage Archive and referenced by URL from `dataset.json`.

### Remote image data

The image data is served as OME-Zarr from the [BioImage Archive](https://www.ebi.ac.uk/bioimage-archive/), accession [S-BIAD2606](https://www.ebi.ac.uk/biostudies/BioImages/studies/S-BIAD2606). The addresses are also in [`bia_s3_links.csv`](bia_s3_links.csv).

<details><summary>Source → OME-Zarr URL</summary>

| Dataset | Source | Alignment to resin HiTT | OME-Zarr URL |
| --- | --- | --- | --- |
| `EM04652_02` | `EM04652_02_slice015_CD16_side1_AF647-to_resinHiTT_TPS` | resampled (thin-plate spline) | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/1d0f88b9-24fa-4339-884e-7117371c7696/2a29112e-1042-49d8-92aa-1fcc015d4a23.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side1_H33342-to_resinHiTT_TPS` | resampled (thin-plate spline) | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/5a16cc4a-ee2c-4bc7-a990-ea220130491c/dfce4a6f-feab-4a0f-b385-e8e16ba27728.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_AF647_PTCs_ROI` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/83d50a42-dad3-4a2c-889d-e01fd8032c9c/dfaeae2e-f12a-4de3-9c9b-7934a3c6f433.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_AF647_glom_part1` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/0f7682c2-e353-4ecc-9feb-06c8f7238152/6033cddb-a210-4d40-925c-f87bc860cac5.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_AF647_glom_part2` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/f472f1ae-7ab8-4427-88c2-084503a7bcea/92242c45-f65d-4aac-b917-972739ab19bd.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_H33342_PTCs_ROI` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/f51a3817-ad62-4da9-bf8b-fd6ca1ff1061/9f38a607-5818-4e7a-b865-969465c3f9af.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_H33342_glom_part1` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/5ee3163d-9cec-4337-a136-eb948c7f19df/06a0dc97-deef-4722-94bc-46dffd250a69.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_CD16_side2_H33342_glom_part2` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/a4a561bd-c7da-414d-812b-7631861cd559/3f98b9ca-5650-4da4-8bd8-5f7b01004e20.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_SBFSEM_G0` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/2c374c57-c049-4b70-9774-0ca687e798f3/6c22ba35-bb60-4905-b397-8c59ee376377.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_SBFSEM_G1` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/523bbb71-3b35-4628-85cc-e72c52b243de/84adb919-5ee6-43c2-8a86-0badf408ae19.ome.zarr` |
| `EM04652_02` | `EM04652_02_slice015_resinHiTT` | reference | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/9dcd02eb-c3f3-4f74-926c-fb17f94cc830/97cea204-5b1f-4188-a25d-d46b2549c0d4.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side1_AF647-to_resinHiTT_TPS` | resampled (thin-plate spline) | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/7e5e9540-340a-40a2-9779-469616d04475/b9c30bba-8ecd-4d36-b08d-07ba528b02b9.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side1_H33342-to_resinHiTT_TPS` | resampled (thin-plate spline) | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/06b46f1d-e47c-4599-b3a9-fbae43f75eec/0731edb3-6e46-4e64-91fa-b09b7c08a79f.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side2_AF647-to_resinHiTT_TPS` | resampled (thin-plate spline) | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/13ff32aa-1727-4bbc-bc12-04ea4e297333/7fe03745-3c5c-43ad-a19e-ca93ec51c6a2.ome.zarr` |
| `EM04654` | `EM04654_slice011_CD16_side2_H33342-to_resinHiTT_TPS` | resampled (thin-plate spline) | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/43536851-5e1e-4e65-9ddd-46a1c79f5c41/3a2118e2-8299-415d-bd2b-1f1c13baa44c.ome.zarr` |
| `EM04654` | `EM04654_slice011_SBFSEM_G0` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/7c2b532c-4542-478a-a0cb-5f13177a7004/40304158-b7ab-486d-869d-7a05b55be4c0.ome.zarr` |
| `EM04654` | `EM04654_slice011_SBFSEM_G0_blood_cells_mask` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/fb7e5b93-b675-4303-bdda-8bb34c536e23/f342fb04-783a-4bd4-b1ad-3e22cae63c66.ome.zarr` |
| `EM04654` | `EM04654_slice011_SBFSEM_G1` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/ecdff653-015f-41f6-88fc-43ff0b59a928/76dd0f63-539a-44e1-9532-ddf733605493.ome.zarr` |
| `EM04654` | `EM04654_slice011_SBFSEM_G1_blood_cells_mask` | affine in view | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/cdf05826-74fc-45b3-9cc5-ae8bcda5be0d/5561a44d-62d6-4337-a31b-e2565489754f.ome.zarr` |
| `EM04654` | `EM04654_slice011_resinHiTT` | reference | `https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD2606/8fd097dd-c538-4c89-8c95-9f00f841f7eb/5b16a311-46b7-4ba8-b192-01abac2f8ece.ome.zarr` |

</details>

### Relation to the BiopsyBrowser

The sources and views here are copied from the BiopsyBrowser's `dataset.json` files (commit [`6ad0c32`](https://github.com/FrancisCrickInstitute/biopsy-browser/commit/6ad0c32f6471402c30c8edff08aa2f2fa364dad6)), keeping only the images listed above and the views that show them in resin HiTT coordinates.
Views that also showed the hydrated HiTT keep everything else, without it.
Source and view names are unchanged, except that `EM04652_02_slice015_CD16_side2_AF647_PTCs_ROI-to_resinHiT` is corrected to `...-to_resinHiTT`.
Each dataset's `default` view is a copy of its `*_all_aligned` view.

## Citation

If you use this data, please cite:

Burrell A, Lawson M, Ronchi P, Xiong X, Albers J, McLean A, Willicombe M, Moran L, Hounsome J, Jones M, Ross G, de Folter J, Hartley M, Uhlmann V, Strange A, Schwab Y, Duke E, Roufosse C, Collinson L. A nanopathology pipeline for clinical research across scales using human tissue. *medRxiv* (2025). [doi:10.1101/2025.08.29.25334660](https://doi.org/10.1101/2025.08.29.25334660)

## License

The contents of this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC-BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE).

The biopsy data in this resource has been anonymised and approved for deposition in a public repository.
