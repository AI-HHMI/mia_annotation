# mia_annotation

Issue tracker and annotation progress board for the MIAAI annotation and proofreading work: one issue per crop to annotate, per prediction to proofread, and per label that was ingested.

**Project board**: https://github.com/orgs/AI-HHMI/projects/1
**Data collection**: `/groups/miaai/miaai/lmd-v0.0.1/` (datasets are requested in [mia_pretraining](https://github.com/AI-HHMI/mia_pretraining))

---

## 1. Open an issue: use a form

**New issue** offers forms, so a request carries what the automation needs. Pick one, go through the steps in order (Step 1, Step 2, ...), fill the required ones (a step marked *optional* can stay empty), and submit.

Open the list of forms: **https://github.com/AI-HHMI/mia_annotation/issues/new/choose** (or **Issues** > **New issue**). Or go straight to a form:

| Form | Direct link | Use it to |
|---|---|---|
| **Proofread a prediction** | https://github.com/AI-HHMI/mia_annotation/issues/new?template=proofread.yml | ask for an automatic segmentation to be proofread in one or more boxes. The title names the final label: `<dataset>_<crop>_manual_gt-<class>-final` |
| **Annotate a crop** | https://github.com/AI-HHMI/mia_annotation/issues/new?template=annotation.yml | ask for a crop to be annotated by hand (source, organism, expansion factor, box, who it is for) |

### How to use a form, step by step

1. Open the list of forms at https://github.com/AI-HHMI/mia_annotation/issues/new/choose (or click **Issues**, then **New issue**).
2. Pick the form from the list and click **Get started**. (A blank issue is still offered at the bottom, but the forms are preferred: the automation reads their answers as written.)
3. Read the short "How this form works" note at the top.
4. Fill the steps in order, Step 1, Step 2, and so on:
   - A step marked **(optional)** can be left empty. Every other step must be filled before you can submit.
   - The grey text in a box shows the format to copy. A dropdown is chosen from its list.
   - Keep the formats exactly (boxes as `Z[start:end], Y[start:end], X[start:end]`, links and paths, `@` before a GitHub user), because the automation reads them.
5. Click **Submit new issue**. The issue is written from your answers, under one heading per step.
6. Then use comments as before, and answer the automation when it asks a question on the issue.
7. If you made a mistake, edit the issue (**...** then **Edit**) or add a comment with the correction; do not open a second issue for the same request.

Formats to keep, because the automation reads them as written:
- boxes: **BBox 1** is required, **BBox 2** is optional, and **More BBoxes** takes box 3 and up, up to 10 (one box per line). One box per field, in either of two ways: start to end, `Z[265:532], Y[678:946], X[572:841]` (the end is not included), or start and size, `X=1000, Y=1000, Z=807, size 482x482x194` (the size in the same axis order as the start). Voxels of the raw image for an annotation; for a proofread request also choose the **Grid** step: whether the box numbers count in the segmentation layer's voxels (for example 9 nm isotropic) or in the raw image's voxels. The same box written twice counts once
- images and predictions: Fileglancer links (or cluster paths). In the proofread form, **Image Data** is the crop folder in the data collection (`.../<crop>.zarr`), **Predictions** is the segmentation to proofread, and the optional **Image the prediction was made from** is the volume the model ran on, when it is not that crop
- people: GitHub users with `@`

**The box is part of the request.** Put it in the **BBox** steps of the annotation or proofread form: it is written into the issue body, and the automation reads it from there. For an annotation request the automation answers with **one Neuroglancer view with all the boxes drawn over the raw image** (one reply for all of them), unless you chose otherwise in the view step. There is no separate form for a box. If a box has to change later (or is added to an issue that is already open), write it in a comment on that issue:

```
Bbox: topLeft X=1000, Y=1000, Z=807 - size 482x482x194 vox
```

(or `Z[265:532], Y[678:946], X[572:841]` with the grid they are in). The automation answers with a Neuroglancer link of the box; reply there if it needs to change. A change comment on an issue that has several boxes is not guessed: say which box and give its new numbers.

**Related issues, links and why (optional, the last step of both forms: annotation Step 14, proofread Step 20).** One related item per line, `issue | link | why`, for example `mia_pretraining#440 | https://fileglancer.int.janelia.org/browse/... | same lab, imaged three days earlier`. Use it for the dataset issue of the raw image, a parent, a sub-issue, a sibling acquisition or the source dataset of the crop, and say why. Every part is optional. When the source of an annotation request is not in the data collection yet, the automation looks for its dataset issue (this box first), creates one if there is none, links your issue under it, and ingests the data before the Neuroglancer view of the boxes follows.

**What the proofread form does with each answer.** The form is the request: nothing else has to be written for the Paintera files to be made.
- **Kind of work**: *Proofread a prediction* covers tracing too. To have full neurons traced as well, list them in **Neurons to trace** (the segment id and a point inside it, in the grid of the boxes); the automation checks that each lies in its box.
- **Image Data**, **Predictions**: the crop and the segmentation to cut the boxes from. **Image the prediction was made from** is named in the automation's report.
- **Resolution of the prediction** (optional): compared with the segmentation's real voxel size; the report says so if they differ, and uses the real value.
- **BBoxes** and **Grid**: the boxes are cut from the segmentation. When the Grid is the raw image, the automation converts the boxes to the segmentation's voxels (rounded outward, so no voxel is lost) and writes both in its report.
- **Done previously** (optional): the label that already exists for this crop (for example `manual_gt-cell-final, see #18`); the report says whether it is in the crop's labels.
- **Hand to**: the people the Paintera files are for.
- **Paintera copies**: 1 or 2 identical copies of each Paintera file (`_copy1`, `_copy2`, checked to be identical, byte for byte).
- **Spreadsheet of the ids in each box**: *Yes* adds one spreadsheet of the segment ids per box, largest first.

**One label (one timepoint) per issue.** For a time series, give the timepoint in the optional **Timepoint** step (proofread: Step 11, annotation: Step 8), for example `t=5`. Leave it empty when the data has no time axis. If the same dataset needs another timepoint, open a new issue for it: that is how the finished issues are organised (#1 to #4, #22 to #24, #1134 to #1137: one crop, one timepoint, one label each). When a timepoint is given, the automation checks that the raw image has it (and says so with the numbers if it does not), fills the board `Timepoint` field (`t=5`), names the timepoint in its replies and in the hand-off comment, and stops to ask if the annotator's export says a different timepoint.

**What to ingest, when the image is not in the data collection yet (annotation form, Step 3).** If the Source is a crop of the data collection already, choose *Not needed*. If the image still has to be ingested first, choose *Only the region around all my boxes* (smaller and quicker: one crop around every box with a margin) or *The whole volume* (kept whole for later use; up to about 300 G voxels, a bigger volume is asked about and the region is used instead). The automation reads this answer when it plans the ingest and says the choice in its approval note.

**Neuroglancer view of the boxes (annotation and proofread forms).** The form asks whether you want a view (annotation: **Step 10**, proofread: **Step 12**), and the next step takes your own link:
1. **Yes, post one view with all the boxes**: the automation posts one Neuroglancer view with all the boxes drawn over the raw image. For a proofread request the boxes count in the grid you chose (for example 9 nm) and are converted to the raw image's voxels, so they sit at the same physical place. For an annotation request the reply is also how the boxes get approved (see below), and it is posted whatever the board `Status` is.
2. **No view needed**: for a proofread request nothing is posted; for an annotation request a short reply lists the boxes (no link), and the approval goes on as usual.
3. **I will paste my own link**: paste it in the next step. For a proofread request it stays in the issue as you wrote it. For an annotation request the reply shows your link instead of a new one. In both cases the automation only adds a note if the boxes drawn in your link differ from the boxes written in the form (a short link has no state to read and is not compared).

A box that falls outside the raw image is reported with its number and never clipped.

**A comment asking for a new box works as before.** If a box has to change, or a different box is proposed, write it in a comment on the issue (`Bbox: topLeft X=1000, Y=1000, Z=807 - size 482x482x194 vox`, or `Z[265:532], Y[678:946], X[572:841]` with the grid): the automation always answers a comment with a new view.

A new dataset or crop is requested in [mia_pretraining](https://github.com/AI-HHMI/mia_pretraining) with its own form.

## 2. What happens to an issue

1. **Box.** A request with a box (or several) is answered with one Neuroglancer link with all the boxes on the raw image. Reply there if it needs to change. When the box is approved, the issue's `Status` becomes `Crop Approved` and the board gets `Bbox`, `Bbox_size`, `Source_Image_Path`, `Fileglancer_Path` and `Last_Updated`.
2. **Annotation or proofreading.** The work is done with the tool named in `Tool` (Amira, Paintera or WebKnossos). For a proofreading request made from the proofread form, nothing more has to be asked: after the approver says yes, the Paintera files are made (a request written by hand, with a comment such as "could you please provide @user with the Paintera formatted labels for the BBoxes?", works the same), and a report with their paths is posted on the issue. The annotation team moves the card through `In Annotation` and the screening rounds (`Screening Queue`, `Initial Screen`, `Fix`, `nth Screen`), or, for proofreading, `Proofreading` and its own screening rounds.
3. **Export.** When the work is done, the annotator replies on the issue with `/export final <folder path>` or `/export snapshot <folder path>`; the path is written the way the computer shows it (Windows `\\prfs.hhmi.org\miaai\...` or `Z:\...`, Mac `smb://prfs.hhmi.org/miaai/...` or `/Volumes/miaai/...`, or `/groups/...`), and a timepoint can follow it (`t=5`). A snapshot is a mid-way copy; a final is the finished label. Reports written the old way (`Exported to <path>`, final or snapshot) are still read for now.
4. **Ingestion.** After the approver's yes, the label is added to the crop in the data collection, a report is posted on the issue, the approver checks it, and the label's board fields are filled. A snapshot leaves `Status` as it is. A final sets `Status` to `manual_gt_ingested` (or `proofread_ingested`, `public_gt_ingested`, `auto_pred_ingested` for the other kinds of label) and renames the issue to the label's name (`<dataset>_<crop>_<label>`). A final of **sparse proofreading** (specific neurons, not every voxel of the boxes) stays a `proofread` label: it is named `proofread-<class>-final`, the Status becomes `proofread_ingested`, and only the dense kind becomes `manual_gt`. Finished work of the annotation team stays together at the top of its Status list: a `manual_gt` final after the last one, a sparse `proofread` final at the top of `proofread_ingested` and the next ones right after it.
5. **Label.** Issues of work done by the annotation team carry the label `mia ann/proof`.

If something is missing or wrong (a source that cannot be read, a box outside the image, a label name that is already taken), the automation asks on the issue and writes nothing until it has an answer. A name that is already taken is answered with `/overwrite` (replace the label) or `/rename` (use another name).

The forms do not set `Status`: the team sets that on the board. From the proofread form the automation fills `Task` (`sparse proofreading` when the form names neurons to trace and its Tasks do not ask for every voxel of the boxes, otherwise `dense proofreading`), `Tool` (Paintera), `Dataset`, `Model_Organism`, the boxes and the paths once the boxes are checked.

## 3. Status

| Status | Meaning |
|---|---|
| `Crop Pending Approval` | a box is proposed and waits for approval |
| `Crop Approved` | the box is approved; the work can start |
| `On Hold` | paused |
| `In Annotation` | being annotated by hand |
| `Screening Queue`, `Initial Screen`, `Fix`, `nth Screen` | the screening rounds of an annotation |
| `Done` | the annotation is complete and waits for ingestion |
| `pre_paintera_proofreading` | a prediction waits to be sent to Paintera |
| `Proofreading` | being proofread in Paintera |
| `Proofread Screening Queue`, `Proofread Initial Screen`, `Proofread Fix`, `Proofread nth Screen` | the screening rounds of proofreading |
| `post_paintera_proofreading` | proofreading is finished and waits for ingestion |
| `manual_gt_ingested`, `public_gt_ingested`, `proofread_ingested`, `auto_pred_ingested` | the final label is in the data collection (the word says what kind of label it is) |
| `In Training` | the data is used in a training run |

## 4. Board fields

| Field | Meaning |
|---|---|
| `Dataset` | the project the data belongs to (Betzig Fish, MammalianLICONN, FlyLICONN, MICrONS, CellMap, ...) |
| `Model_Organism` | Zebrafish, Mouse, Drosophila, C. elegans, Human, ... |
| `Task` | `dense annotation`, `sparse annotation`, `dense proofreading`, `sparse proofreading`, `assessment` |
| `Structure_of_Interest_1`, `_2` | neurons, cells, mitochondria, synapses, nuclei |
| `Tool` | Amira, Paintera or WebKnossos |
| `OG Annotator` | the annotator's full name |
| `Timepoint` | for time series, for example `t=5` |
| `Source_Image_Path` | the raw image (cluster path of the crop's `raw`) |
| `Fileglancer_Path` | the link to see the crop |
| `Bbox`, `Bbox_size` | the box in voxels, and its size in voxels and microns |
| `Proofread_Needed_Path` | the prediction to proofread |
| `Proofread_Export_Path`, `GT_Export_Path` | where the proofreader's or annotator's export is |
| `Proofread_Ingested_Path`, `GT_Ingested_Path` | where the ingested label is in the data collection |
| `Label_Class`, `Segmentation_Type`, `Provenance`, `Proofreading_Status`, `Coverage` | what the label is (see the label rules below) |
| `Label_Count` | the number of objects in the label |
| `Completion_Pct` | percent of the work done |
| `Last_Updated` | date of the last change to the label |
| `WK_Link`, `WK_Ann_Link` | WebKnossos dataset and annotation links |
| `Priority` | P1, P2, P3 |

### Label fields
- `Segmentation_Type`: `instance` (every object its own id), `semantic` (each value is a class), `point`
- `Provenance`: `manual_gt` (made by hand), `proofread`, `auto_pred` (automatic prediction), `public_gt` (public ground truth)
- `Proofreading_Status`: `unreviewed`, `partial`, `full`, `expert_reviewed`, ...
- `Coverage`: `dense_volume`, `full_volume`, `sparse_crop`, `sparse_points`

## 5. Issue labels

`mia ann/proof` (annotated or proofread by the annotation team), the tool labels `Amira`, `Paintera`, `WebKnossos`, and the dataset labels `Betzig Fish`, `LICONN Cell Bodies`, `LICONN Organelles`, `MICrONS`.
