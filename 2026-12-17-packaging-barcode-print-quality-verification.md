---
title: "Packaging Barcode Print Quality: Design Rules and Supplier Verification Before Production"
date: 2026-12-17
tags: [barcode print quality, packaging design, barcode verification, packaging procurement, retail packaging]
category: knowledge-base
---

A barcode that scans from a designer's screen can still fail on a finished package. GS1's quality guidance identifies inadequate quiet zones, reduced bar height, poor contrast, damaged printing and unsuitable placement as common problems. The purchasing question is therefore concrete: what must a packaging supplier demonstrate before you approve production? [GS1's barcode quality checklist](https://support.gs1.org/support/solutions/articles/43000734141) provides the starting point.

Treat the barcode as a functional packaging feature with its own specification and acceptance evidence. This article focuses on printed retail packaging, particularly cartons, labels and flexible packs. It explains how to reserve space, choose a suitable printed surface and agree verification requirements. It does not prescribe one minimum size or grade for every barcode: those depend on the symbol and scanning application.

## 1. Specify the scanning job before allocating artwork space

Begin with the destination. Will the code identify a consumer item at checkout, a shipping case in a warehouse, or a website for a shopper? Tell the designer and printer which symbol and data the receiving system requires. A visually similar code is not evidence that it carries the right information or suits the intended scanner.

Create a short barcode specification alongside the packaging drawing. Record the product identifier, symbol type, intended scanning environment, required dimensions, human-readable text and applicable customer requirements. Have the brand's product-data owner approve the encoded identifier separately from the artwork. This separates two decisions that otherwise become one ambiguous instruction: “please add the barcode.”

Reserve space for the complete symbol, including its quiet zones. These clear areas help a scanner distinguish the barcode from surrounding artwork. They are functional space, so a nearby recycling icon, decorative border or product description cannot simply occupy them. GS1's 2026 printing playbook says quiet zones must remain clear through artwork revisions and be evaluated after finishing and forming. [GS1 2D Barcode Playbook for Creation and Printing](https://ref-pd.gs1.org/sme-guidance/2d-barcode-creation-and-printing-playbook/1.0.0/)

Ask the barcode provider to generate the symbol at the intended production size. For UPC artwork, GS1 US advises preserving the relationship between height and width, avoiding bar-height truncation and regenerating artwork when a different size is required. Squeezing a barcode horizontally or cutting its height to fit a crowded panel undermines the intended geometry. [GS1 US placement and printing guidance](https://www.gs1us.org/upcs-barcodes-prefixes/how-to-use-your-upc-barcodes/place-barcodes-on-products)

For procurement, make the reserved area visible on the approved layout. Include a note that later copy changes must trigger another barcode-space review. This is especially useful for multilingual packs: the final translation often arrives after the first design approval, when unused-looking areas become tempting places for extra text.

There is a practical limit to a digital check. A PDF can show intended geometry and separation from graphics; it cannot establish how the actual ink, material and converted package will perform. Keep artwork approval and finished-sample approval as distinct milestones in the purchase order.

## 2. Choose the surface and finishing around readability

Black bars on a white background are the safest starting point for conventional retail barcodes. GS1 US advises against red or reddish bars and explains that the spaces and quiet zones also need a suitable background. A brand colour that looks dark to a person is not automatically a good scanner colour. [GS1 US colour guidance](https://www.gs1us.org/upcs-barcodes-prefixes/how-to-use-your-upc-barcodes/place-barcodes-on-products)

On transparent packaging, evaluate the background with the product inside. GS1 Australia specifically flags the possibility that package contents can affect contrast. Its checklist also calls for checking the final formed product and ensuring that shrink-wrap, tape or other printing does not obscure the symbol. [GS1 Australia barcode checklist](https://www.gs1au.org/resources/how-to-guides/checklist-for-generating-barcodes)

Consider three approaches when requesting a quotation:

| Approach | When to consider it | Evidence to request |
| --- | --- | --- |
| Direct print on the package | The structure offers a suitable, accessible print area | A finished sample using the quoted material, ink and finish |
| A reserved light background panel | Transparency or surrounding artwork could compromise contrast | A sample showing the actual background treatment with the contents present |
| A separate printed label | The main artwork leaves insufficient usable space, or identification must be applied later | Verification of the label and a check of its final application position |

These are design options, not automatic approvals. Compare quotations with the same evidence requirement. A cheaper label price is difficult to assess if one quote includes application and verification while another includes only loose labels.

Review placement on a physical mock-up. Mark folds, seams, closures and likely label positions, then assemble the package as it will be sold. GS1's quality checklist warns about wrinkling, packaging obstructions and positioning on cylindrical surfaces. For a bottle or curved pack, request a placement review rather than assuming a barcode that fits the flat label will be fully accessible after application. [GS1 quality guidance](https://support.gs1.org/support/solutions/articles/43000734141)

Finish selection needs the same discipline. A plain paper proof does not represent a laminated pouch or decorated carton. Ask for the barcode to be evaluated after the specified finishing steps. If the printer proposes a material or finish substitution, require a fresh assessment of the affected sample before accepting the change. This is a suggested purchasing control, not a claim that every finish causes a scanning problem.

## 3. Buy verification evidence, then control repeat orders

A successful scan is useful feedback, but it is not a complete print-quality assessment. GS1 Greece distinguishes ordinary readability from verification using specialist equipment. It identifies ISO/IEC 15416 for linear barcode print quality and ISO/IEC 15415 for relevant two-dimensional symbols. [GS1 Greece verification guidance](https://www.gs1greece.org/en/support/verification)

Before issuing the purchase order, agree who will verify the finished sample: the printer, an independent service or the relevant GS1 member organisation. Specify the applicable GS1 and customer acceptance requirements, including the grade and measurement conditions where required. Avoid copying a grade from an unrelated packaging application.

Request a report tied to the actual product identifier and artwork revision. Ask it to identify the tested sample, symbol, result and measurement settings so the evidence can be traced to the order. Retain the corresponding physical sample. GS1 Greece requests original final printed samples, preferably complete packaging, for its service. [GS1 Greece sample requirements](https://www.gs1greece.org/en/support/verification)

Use the following release sequence as a purchasing workflow:

1. Approve the encoded product data and its human-readable counterpart.
2. Approve the artwork geometry and reserved clear area.
3. Review a formed sample with the specified material and finish.
4. Obtain the agreed verification evidence and resolve failures before release.
5. Agree production sampling and retain reports against the batch and revision.

The sampling frequency belongs in the supplier agreement. One approved sample does not describe every unit in a run. GS1 Australia recommends regular print-quality verification during production; translate that principle into a documented plan with your supplier rather than treating the first proof as permanent approval. [GS1 Australia production checks](https://www.gs1au.org/resources/how-to-guides/checklist-for-generating-barcodes)

Also distinguish a decoding failure from a product-data failure. GS1 Ireland explains that a readable barcode may return no product information because the relevant retailer's database has not been populated or linked correctly. Investigate the identifier and trading-partner setup before ordering a packaging reprint. [GS1 Ireland troubleshooting guidance](https://resources.gs1ie.org/helpdesk/why-isnt-my-barcode-scanning)

For repeat orders, attach the approved specification and revision to the reorder. Ask the supplier to flag changes in material, printing, finishing or placement so you can decide what needs renewed evaluation. Barcode quality becomes easier to manage when approval follows the manufactured package rather than an old design file.

When preparing a packaging brief for Bubbpack, include the scanning application, reserved barcode area and verification deliverables alongside the box dimensions and artwork. To discuss your next packaging project, visit [bubbpack.com](https://bubbpack.com/).

**References**

- [GS1: What should I check to ensure good quality barcodes?](https://support.gs1.org/support/solutions/articles/43000734141)
- [GS1: 2D Barcode Playbook for Creation and Printing, release 1.0, June 2026](https://ref-pd.gs1.org/sme-guidance/2d-barcode-creation-and-printing-playbook/1.0.0/)
- [GS1 US: Barcode Placement and Printing Guidelines](https://www.gs1us.org/upcs-barcodes-prefixes/how-to-use-your-upc-barcodes/place-barcodes-on-products)
- [GS1 Australia: Checklist for generating barcodes](https://www.gs1au.org/resources/how-to-guides/checklist-for-generating-barcodes)
- [GS1 Greece: Barcode Verification](https://www.gs1greece.org/en/support/verification)
- [GS1 Ireland: Why isn't my barcode scanning?](https://resources.gs1ie.org/helpdesk/why-isnt-my-barcode-scanning)
