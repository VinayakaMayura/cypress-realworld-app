# Requirement Ledger Log

Append-only, never hand-edited, never trimmed - one entry per `check-requirement-ledger.sh` run, in chronological order. This is the persisted audit trail for every ID-referential-integrity check this package's own generation ran, so a later reviewer can verify a citation (e.g. a `tech-spec.md` `Satisfies:` tag) against what the script actually returned at that point, not just trust the narrative around it.

## 2026-12-21T11:50:03+00:00 — phase5-precheck

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 1.0,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 1.0,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 8,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 0,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-003",
        "OP-EXP-004",
        "OP-RSP-001",
        "OP-RSP-002",
        "OP-RSP-003",
        "OP-RSP-004",
        "OP-RSP-005",
        "OP-RSP-006",
        "OP-RSP-007"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 39
    },
    "prd_requirement": {
      "available": false,
      "defined_count": 0
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": false,
      "mismatches": [],
      "prd_coverage_pct": null,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": false,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": false,
    "tech_spec_files": [],
    "tests_files": [],
    "missing_tech_spec_heading": [
      "EXP-001",
      "EXP-002",
      "EXP-003",
      "EXP-004",
      "RSP-001",
      "RSP-002",
      "RSP-003",
      "RSP-004",
      "RSP-005",
      "RSP-006",
      "RSP-007",
      "RSP-008",
      "RSP-009",
      "RSP-010",
      "RSP-011",
      "RSP-012",
      "RSP-013",
      "RSP-014",
      "RSP-015",
      "RSP-016"
    ],
    "missing_tests_heading": [
      "EXP-001",
      "EXP-002",
      "EXP-003",
      "EXP-004",
      "RSP-001",
      "RSP-002",
      "RSP-003",
      "RSP-004",
      "RSP-005",
      "RSP-006",
      "RSP-007",
      "RSP-008",
      "RSP-009",
      "RSP-010",
      "RSP-011",
      "RSP-012",
      "RSP-013",
      "RSP-014",
      "RSP-015",
      "RSP-016"
    ],
    "complete": false
  }
}
```

## 2026-12-21T11:55:51+00:00 — phase6-step6.7-postcheck

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 0.95,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 0.8,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 4,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-003",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-002",
        "OP-RSP-003",
        "OP-RSP-004",
        "OP-RSP-005",
        "OP-RSP-006",
        "OP-RSP-007",
        "OP-RSP-008"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 39
    },
    "prd_requirement": {
      "available": false,
      "defined_count": 0
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": false,
      "mismatches": [],
      "prd_coverage_pct": null,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": false,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

## 2026-12-21T11:56:21+00:00 — phase7-step1-prd-coverage

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 0.95,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 0.8,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 4,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-003",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-002",
        "OP-RSP-003",
        "OP-RSP-004",
        "OP-RSP-005",
        "OP-RSP-006",
        "OP-RSP-007",
        "OP-RSP-008"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 39
    },
    "prd_requirement": {
      "available": true,
      "defined_count": 24
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": true,
      "mismatches": [],
      "prd_coverage_pct": 100.0,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": true,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

## 2026-12-21T11:59:59+00:00 — phase7-final-postcheck

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 0.95,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 0.8,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 4,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-003",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-002",
        "OP-RSP-003",
        "OP-RSP-004",
        "OP-RSP-005",
        "OP-RSP-006",
        "OP-RSP-007",
        "OP-RSP-008"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 39
    },
    "prd_requirement": {
      "available": true,
      "defined_count": 24
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": true,
      "mismatches": [],
      "prd_coverage_pct": 100.0,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": true,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

## 2026-12-21T12:13:45+00:00 — spec-review-walkthrough-phase0

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 0.95,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 0.8,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "AI-76",
        "AI-77",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 4,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-003",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-002",
        "OP-RSP-003",
        "OP-RSP-004",
        "OP-RSP-005",
        "OP-RSP-006",
        "OP-RSP-007",
        "OP-RSP-008"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 39
    },
    "prd_requirement": {
      "available": true,
      "defined_count": 24
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": true,
      "mismatches": [],
      "prd_coverage_pct": 100.0,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": true,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

## 2026-12-21T12:28:27+00:00 — spec-review-walkthrough-session

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 0.95,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 0.8,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "AI-76",
        "AI-77",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 4,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-004",
        "OP-RSP-007",
        "OP-RSP-008"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 40
    },
    "prd_requirement": {
      "available": true,
      "defined_count": 24
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": true,
      "mismatches": [],
      "prd_coverage_pct": 100.0,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": true,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

## 2026-12-21T12:35:04+00:00 — tech-spec-review-walkthrough-phase0

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 0.95,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 0.8,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "AI-76",
        "AI-77",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 4,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-004",
        "OP-RSP-007",
        "OP-RSP-008"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 40
    },
    "prd_requirement": {
      "available": false,
      "defined_count": 0
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": false,
      "mismatches": [],
      "prd_coverage_pct": null,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": false,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

## 2026-12-21T13:04:22+00:00 — tech-spec-review-walkthrough-session

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 1.0,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 1.0,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "AI-76",
        "AI-77",
        "CAD-001",
        "CAD-002",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 0,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-004",
        "OP-RSP-007",
        "OP-RSP-008",
        "OP-TECH-001",
        "OP-TECH-002",
        "OP-TECH-003",
        "OP-TECH-004"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 41
    },
    "prd_requirement": {
      "available": false,
      "defined_count": 0
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": false,
      "mismatches": [],
      "prd_coverage_pct": null,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": false,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

## 2026-12-21T13:22:54+00:00 — qa-plan-review-2026-12-21

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 1.0,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 1.0,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "AI-76",
        "AI-77",
        "CAD-001",
        "CAD-002",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 0,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-004",
        "OP-RSP-007",
        "OP-RSP-008",
        "OP-TECH-001",
        "OP-TECH-002",
        "OP-TECH-003",
        "OP-TECH-004"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 41
    },
    "prd_requirement": {
      "available": false,
      "defined_count": 0
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": false,
      "mismatches": [],
      "prd_coverage_pct": null,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": false,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

## 2026-12-21T13:27:58+00:00 — tech-spec-review-walkthrough-session

```json
{
  "package_dir": "docs/specs/AI-75-reports-insights/spec",
  "spec_files": [
    "01-reports-summary-top-payees.spec.md",
    "02-transaction-csv-export.spec.md"
  ],
  "confidence": {
    "note": "how sure a reader should be in this package's own readiness, not a check of any single citation - three already-computed signals: AC completeness (edges.verifies.coverage_pct), how settled open Product Decisions are relative to requirement count, and in_scope_coverage cleanliness. Weights are module-level constants (_SPEC_CONFIDENCE_WEIGHTS), not an LLM's own sense of readiness.",
    "score": 1.0,
    "label": "High",
    "ac_completeness": 1.0,
    "op_settledness": 1.0,
    "in_scope_cleanliness": 1.0
  },
  "nodes": {
    "requirement": {
      "defined_count": 20,
      "orphaned": [],
      "invented_or_typo": [
        "AI-52",
        "AI-75",
        "AI-76",
        "AI-77",
        "CAD-001",
        "CAD-002",
        "UTF-8"
      ],
      "archived_count": 0
    },
    "business_rule": {
      "defined_count": 7,
      "invented_or_typo": []
    },
    "open_point": {
      "defined_count": 0,
      "invented_or_typo": [
        "OP-EXP-001",
        "OP-EXP-002",
        "OP-EXP-004",
        "OP-QA-001",
        "OP-QA-002",
        "OP-QA-003",
        "OP-QA-004",
        "OP-RSP-001",
        "OP-RSP-004",
        "OP-RSP-007",
        "OP-RSP-008",
        "OP-TECH-001",
        "OP-TECH-002",
        "OP-TECH-003",
        "OP-TECH-004"
      ]
    },
    "nfr": {
      "defined_count": 6,
      "invented_or_typo": []
    },
    "acceptance_criterion": {
      "defined_count": 41
    },
    "prd_requirement": {
      "available": false,
      "defined_count": 0
    }
  },
  "edges": {
    "elaborates": {
      "note": "every \u00a75 Business Rule Ref cell and every \u00a76 Elaborates: tag must name each other",
      "mismatches": []
    },
    "verifies": {
      "note": "every \u00a75 AC Ref cell and every \u00a710 AC row's own Req ID column must name each other",
      "mismatches": [],
      "coverage_pct": 100.0,
      "missing_positive": [],
      "no_ac_at_all": [],
      "missing_negative_advisory": [
        "EXP-003",
        "RSP-002",
        "RSP-004",
        "RSP-005",
        "RSP-006",
        "RSP-007",
        "RSP-009",
        "RSP-010",
        "RSP-012",
        "RSP-013",
        "RSP-014",
        "RSP-016"
      ]
    },
    "implements": {
      "note": "every \u00a75 PRD Ref cell must cite a real requirement defined in the source PRD's own Functional/Non-Functional Requirements sections",
      "available": false,
      "mismatches": [],
      "prd_coverage_pct": null,
      "prd_requirements_uncovered": []
    },
    "requires": {
      "note": "every \u00a77 'Required By' cell must name a real, defined requirement ID",
      "invalid_requirement_ids": []
    },
    "grounds": {
      "note": "every spec's own grounded_in frontmatter entry must be a real node_id in capability-nodes.csv",
      "available": false,
      "invalid_targets": {},
      "capability_contains_edges_loaded": 0
    },
    "in_scope_coverage": {
      "note": "every \u00a75 Req ID must be cited by at least one \u00a71.2 In Scope bullet's own trailing (`<PREFIX>-NNN`, ...) citation, and every such citation must name a real, defined Req ID or NFR ID - a bullet with zero citations at all is a scope commitment with nothing in \u00a75/\u00a78 backing it",
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "prd_in_scope_coverage": {
      "note": "same check, one level up - the source PRD's own \u00a77 In Scope bullets against its own Functional/Non-Functional Requirements sections. Only available when prd_path was given.",
      "available": false,
      "missing_in_scope_citation": [],
      "orphaned_in_scope_bullets": [],
      "invented_in_scope_citations": []
    },
    "repo_classification_consistency": {
      "note": "impacted-repositories.md is documented as a mechanical union of every Req ID's own \u00a71 Technical Approach repo-line (Step 6.1) - never a second, independently-debated classification. This checks the union actually matches its own inputs, both directions. Requires impacted_repositories_path and that file's own `Requirement IDs` column to be populated - unavailable (not a mismatch) otherwise.",
      "available": false,
      "missing_from_impacted_repositories": [],
      "extra_in_impacted_repositories": [],
      "consistent": true
    }
  },
  "section_1_2_vs_3": {
    "note": "tech-spec.md-only check (a different skill/file) - whole-document set comparison, not per-block. A package with no file literally named tech-spec.md (the post-split shape - see tech_test_completeness below) trivially agrees, nothing found either side.",
    "in_section_1_2_not_in_section_3": {
      "ids": [],
      "severity": "advisory",
      "reason": "legitimate per tech-spec-template.md Rule 12's exception - confirm inline, don't treat as a bug report"
    },
    "in_section_3_only": {
      "ids": [],
      "severity": "real_gap",
      "reason": "every \u00a73 row's mechanism must be owned by some \u00a71.2 block"
    },
    "agree": true
  },
  "tech_test_completeness": {
    "note": "every \u00a75 Req ID must have a matching #### heading in some per-spec <NN>-slug.tech-spec.md and <NN>-slug.test-plan.md - the lighter, one-way replacement for section_1_2_vs_3 now that tech-spec.md has split into tech-spec-prd.md + per-spec files (04-memory/proposals/unified-spec-tech-test-generation-and-review.md)",
    "available": true,
    "tech_spec_files": [
      "01-reports-summary-top-payees.tech-spec.md",
      "02-transaction-csv-export.tech-spec.md"
    ],
    "tests_files": [
      "01-reports-summary-top-payees.test-plan.md",
      "02-transaction-csv-export.test-plan.md"
    ],
    "missing_tech_spec_heading": [],
    "missing_tests_heading": [],
    "complete": true
  }
}
```

