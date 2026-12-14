# CampusMatch dataset: 152 generated student scenarios

The apartment rows are real advertised snapshots. Student preferences, choices and profile prose are generated examples, not a recruited student survey. No names, NetIDs, fake consent or fake completion dates are included. IDs use SIM_001 through SIM_152.

| File | Rows | Purpose |
| --- | ---: | --- |
| student_profiles.csv | 152 | 57 columns including housing preferences and individual informal summaries |
| comparison_responses.csv | 1,824 | Twelve actual-listing comparisons per profile; 1712 binary labels, 66 ties and 46 skips |
| ranking_responses.csv | 1,216 | Separate eight-offer ranking task for every profile |
| listings.csv | 170 | Actual advertised offers across 82 buildings and five companies |
| student_responses.jsonl | 152 | One nested profile, twelve comparisons and one ranking per line |

All CSVs use UTF-8, a header row, comma separation and blank cells for null values. JSONL uses JSON null. Join profiles to responses using student_id; join apartment_a_id, apartment_b_id or listing_id to listings.listing_id. data_dictionary.csv documents the columns.

The fixed split is 106 training profiles, 23 validation profiles and 23 test profiles. Listings use 50/16/16 disjoint training/validation/test building groups. Profile prose, IDs and generation-family fields are never model features. Final model settings are chosen on validation only.

The writing is intentionally varied and conversational. It is illustrative writing, not quotations from real students. Lifestyle preferences such as quiet, cleanliness, smoking, maintenance and access are recorded but are not treated as verified apartment attributes. Relative choice questions can compare imperfect options; the recommendation app separately applies hard requirements.

Generation details are documented here, in DATA_CARD.md and in dataset_metadata.json instead of repeated row-level origin columns. Comparison exports contain IDs, split, displayed apartments, choice and binary label. Checksums and the fixed generation protocol travel with the files. The data do not come from an existing ML benchmark. To reproduce generated responses, run generate_data.py --output ../fresh_data from the full project; it refuses to overwrite existing responses.
