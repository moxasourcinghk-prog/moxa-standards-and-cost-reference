# Global & China Moxa Standards (2026), COA Audit & Open-Book Costing Reference

An open, plain-English technical reference maintained by **[Moxa Sourcing](https://moxasourcing.com)** (Beijing Cangxiaoman Technology Co., Ltd.; unrelated to industrial networking company Moxa Inc.) to help overseas acupuncture clinics, TCM distributors, and wellness brands audit Chinese mugwort (*Artemisia argyi*) specifications, lab reports, and quotes transparently.

## Free Interactive Web Tools & Registries
- **[China Moxa & Mugwort Export Guide (65 Product-Form HS Codes, CIQ Flags & 8-Market Compliance)](https://moxasourcing.com/moxa-export-guide/)** — Searchable 65-form export HS reference covering raw botanicals, moxa rolls/cones, extracts, warming patches, hardware, home textiles, food/tea, and massage tools (downloadable below as [CSV](moxa-china-hs-65-forms.csv) and [JSON](moxa-china-hs-65-forms.json)).
- **[Landed Cost Calculator (5 Languages: EN / ZH / DE / ES / HU)](https://moxasourcing.com/landed-cost-calculator/)** — Editable duty, VAT, freight, and DDP vs. buyer-arranged clearance comparator.
- **[Global & China Moxa & Moxibustion Standards Directory (2026)](https://moxasourcing.com/blog/global-china-moxa-moxibustion-standards-directory/)** *(short link: `https://moxasourcing.com/moxa-standards/`)* — 173 searchable entries across `ISO 21366:2026`, `ISO 20759:2023`, `ISO 18666:2021`, `GB/T 40976-2021`, `GB/T 40975-2021`, `GB 44246-2024`, `GB/T 191-2025`, 17 `T/HBAS 083–099-2025` Qiai OEM specs, official October 2026 withdrawal notices covering Nanyang `DB4113/T 048/021/106/003` and Henan `DB41/T 2333-2022`, active CNIPA Announcement No. 601 GI recognition, and 7 mis-citation traps.
- **[Moxa Quality Journey (9-Stage Standards & Yield Guide)](https://moxasourcing.com/moxa-quality-journey/)** — Maps active Chinese national and provincial standards (`GB/T 40976-2021`, `GB/T 40975-2021`, `DB42/T 1524-2019`, `DB42/T 2172-2023`, `DB42/T 2503-2026`) plus Oct 2026 withdrawn DB notices and CNIPA No. 601 alongside supplier marketing claims vs. verifiable checks.
- **[Moxa Product Builder (Open-Book Cost Calculator & Quote Comparator)](https://moxasourcing.com/moxa-product-builder/)** — Models 50+ bilingual (EN/ZH) variables across loose moxa wool, rolls, cones, cakes, and heat packs so buyers separate net weight, refining-fee denominators, packaging MOQs, and DDP landed freight.

## Key B2B Verification & Technical Guides
- [How to Audit a Chinese Moxa Lab Report (COA): 10-Point Buyer Checklist & 7 Mis-Cited Standards](https://moxasourcing.com/blog/how-to-audit-chinese-moxa-lab-report-coa-fake-standards/)
- [GB/T 40976-2021 & GB/T 40975-2021 Plain-English Buyer Guide](https://moxasourcing.com/blog/gbt-40976-2021-gbt-40975-2021-china-moxa-standards-buyer-guide/)
- [Japanese Moxa vs. Chinese Moxa: Modern China Wholesale Spec Translation](https://moxasourcing.com/blog/japanese-moxa-vs-chinese-moxa-wholesale-supplier-guide/)
- [Gourd Moxibustion Wholesale & Clinic Technical Guide (13 Chapters)](https://moxasourcing.com/gourd-moxibustion/)
- [Private-Label Moxa for Wellness Brands](https://moxasourcing.com/private-label-moxa/) · [Commercial AI Moxibustion Robots (5-Series OEM)](https://moxasourcing.com/moxibustion-robots/)

## Open-Book Costing Sanity Formula
`Yield % = (Usable Moxa Wool Output / Dry Raw Input) × 100`
Always confirm whether a supplier's refining fee is quoted per kg of **raw input** or per kg of **finished wool output** (at 10:1, confusing the denominator creates a 10× processing-cost error).

---

# Moxa China HS Reference: 65 Product Forms

An English reference dataset for sourcing teams, importers, and customs brokers researching moxa, mugwort, and related goods exported from China. The 65 form records span 11 categories, including raw botanicals, formed moxa, extracts, warming products, tools, and retail sets. The records follow the form IDs in the [China Moxa and Mugwort Export Guide](https://moxasourcing.com/moxa-export-guide/), inspected on 2 December 2026.

This dataset provides research candidates only. It does not determine a legally applicable classification, duty, tax, inspection, or permit. A product name by itself is insufficient. Use the actual ingredients, processing, construction, intended use, labels, packaging, and shipment date to verify the China export declaration and the destination import classification separately. China declaration codes do not carry over to the destination's national tariff lines.

## Files and fields

- [CSV](moxa-china-hs-65-forms.csv): one UTF-8 row per form. The five code columns contain pipe-delimited text values. Import them as text.
- [JSON](moxa-china-hs-65-forms.json): the same 65 records with code lists as arrays of strings and source metadata.
- `form_id`, `category_id`, `category`, `product_form`: the public guide's form identifiers and English labels. Some rows describe related variants or classification scenarios, so 65 rows does not mean 65 unique tariffs.
- `hs6_candidates`: six-digit HS subheadings shown in the guide, formatted as `NNNN.NN`. `hs4_heading_references` stores four-digit heading references separately.
- `china_declaration_10_digit_candidates`: ten-digit China declaration candidates with a matching six-digit prefix in the same row. `shorter_references_from_guide_declaration_column` preserves separately any six- or eight-digit values displayed in that column. These shorter values do not specify a complete ten-digit declaration code.
- `unpaired_material_dependent_china_10_digit_source_references`: source-only material-dependent examples. For F5 the guide lists three ten-digit values without corresponding HS six-digit entries.
- `china_guide_supervision_hint` and `china_guide_quarantine_hint`: reference hints summarized from the guide. A displayed flag can differ by code, origin, goods, or shipment. No flag shown in the guide does not establish an exemption.
- `verification_note`, `classification_status`, `source_url`: the item-specific decision points, the constant `candidate_only` status, and the public guide.

## How to use it

1. Match the form to the specification and retail packaging (for example, A3 distinguishes loose moxa fibre from a finished roll or dressing; C2 separates pure hydrosol from formulated skincare).
2. Check the applicable China declaration code, scope, and control requirements in [China Customs search services](https://online.customs.gov.cn/ocportal/mySearch/) and the current [China tariff schedule notice](https://gss.mof.gov.cn/gzdt/zhengcefabu/202512/t20251231_3981044.htm).
3. Verify the tariff treatment and controls in the destination, for example via [EU Access2Markets](https://trade.ec.europa.eu/access-to-markets/en/home) or the [US Harmonized Tariff Schedule](https://hts.usitc.gov/). [IPPC ISPM 12](https://www.ippc.int/en/publications/609/) explains the phytosanitary certificate framework.
4. Use your verified duty and tax assumptions in the [Landed Cost Calculator](https://moxasourcing.com/landed-cost-calculator/) to compare quotes and distinguish cash outlay from potentially recoverable tax.

## EU classification example for self-heating products

The guide's 3824.99 entry for E1 is a research candidate. In Case C-182/19, paragraphs 39–58, the Court of Justice of the European Union concluded that the particular self-heating pain-relief patches and belts at issue came under CN heading 3005. Implementing Regulation (EU) 2020/868 then repealed Regulation (EU) 2016/1140. The judgment concerns the goods described in that case and does not assign a code to Moxa Sourcing eye masks, ordinary warming patches, or China export declarations. Verify the objective characteristics of the goods and the rules for the destination and date of import. The EU's 2027 CN applies from 1 January 2027. [Judgment, paragraphs 39–58](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:62019CJ0182) · [Repeal, Article 1](https://eur-lex.europa.eu/eli/reg_impl/2020/868/oj) · [European Commission notice on the 2027 CN](https://taxation-customs.ec.europa.eu/news/commission-publishes-2027-version-combined-nomenclature-2026-10-30_en)

---

Maintained by **[Moxa Sourcing](https://moxasourcing.com)** · Contact [sales@moxasourcing.com](mailto:sales@moxasourcing.com) · Published openly for reference under CC BY 4.0 (attribution to Moxa Sourcing).
