---
mode: solo
unique_milestone_ids: false
git:
  isolation: none
  auto_push: true
  push_branches: true
  auto_pr: false
  merge_strategy: squash
  remote: gsd
parallel:
  auto_merge: auto
  enabled: true
phases:
  require_slice_discussion: false
  skip_research: true
  skip_reassess: true
  skip_slice_research: false
notifications:
  enabled: true
token_profile: balanced
context_management:
  observation_masking: true
  compaction_threshold_percent: 80
context_selection: smart
enhanced_verification: true
enhanced_verification_pre: false
enhanced_verification_post: false
show_token_cost: true
github:
  enabled: true
  repo: twist3dimages/open-gsd-config
dynamic_routing:
  enabled: true
auto_visualize: true
---
