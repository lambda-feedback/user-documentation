## Release 2026-12-15
- **1217-meq-graphs** - Add response-rate graphs to the MEQ overview
- **1217-meq-toolbar** - Improve the MEQ toolbar
- **1217-box-plots** - Show outliers in box plots
- **b1219-skip-retries-on-forbidden-queries** - Improve error handling
- **b1220-skip-question-locks-for-view-only-teachers** - Improve error handling for view-only teachers

## Release 2026-12-10
- **b1218-upgrade-node** - Upgrade Node to v24.24.0

## Release 2026-12-08
- **b1201-response-area-tweaks** - Improve the layout of Table and Matrix response areas
- **b1207-migrate-callLLM-params** - Move callLLM response areas to model tiers
- **b1208-migrate-chatgpt-to-callllm** - Migrate chatGPT response areas to callLLM
- **b1215-split-eval-function-sentry-errors-per-function** - Improve the error reports of evaluation functions
- **b1216-scrub-sentry-request-data** - Improve error reporting

## Release 2026-12-04
- **b1176-dynamic-grouping-preselect-students** - Let teachers select the students to include in Dynamic Grouping
- **b1176-dynamic-grouping-preselect-students-qa-01** - Improve the student selection in Dynamic Grouping
- **b1203-config-panel-tweaks** - Open the response area configure panel wider by default
- **b1203-response-section** - Improve the response section of the configure panel
- **b1203-cases-feedback** - Improve the cases in the configure panel
- **b1203-tests** - Show test feedback as students see it
- **b1209-matrix-test-sizes** - Fix the dimensions of new tests in Matrix and Table response areas
- **b1210-prevent-overlapping-canvas-saves** - Prevent overlapping Canvas saves
- **b1211-cache-public-tenant-lookup** - Improve API performance
- **b1213-fix-intermittent-elb-502s-on-graphql** - Fix intermittent API errors

## Release 2026-11-18
- **b1159-meq-show-scores-on-results-page** - Show MEQ module and teacher scores on the results page
- **b1198-show-comments-to-moderate-for-open-meqs-in-moderators-recap** - Improve the MEQ moderators recap email
- **b1199-ignore-moderation-for-deleted-sets** - Ignore moderation for deleted Sets
- **b1166-module-overview-tab-design** - Redesign the module overview tab
- **b546-more-chats-per-question** - Let students start several chats on the same Question

## Release 2026-11-13
- **b1160-meq-improve-moderation-navigation** - Improve MEQ moderation navigation
- **b1161-meq-show-moderators-on-results-page** - Show MEQ moderators on the results page
- **b1170-bucket-submission-times** - Show approximate submission times in MEQ moderation
- **b1170-likert-sorted** - Sort MEQ Likert answers in a fixed order
- **b1192-meq-ignore-errors-and-flags-from-meq-sets** - Hide errors and flags from MEQ Sets
- **b1187-dynamic-grouping-ui-enhacement-i** - Add a grouping summary and collapsible groups to the Dynamic Grouping results
- **b1149-enhance-dynamic-grouping-css** - Improve the Dynamic Grouping CSV export
- **b1172-response-area-configure-restructure** - Restructure the response area configure panel
- **b1174-response-area-improvements** - Make response areas more consistent for students and teachers

## Release 2026-11-12
- **b1196-node-upgrade-november-2026** - Upgrade Node to v24.22.3
- **b1133-settings-button-on-meq-page** - Add setting button to MEQ Sets

## Release 2026-11-11
- **b1184-meq-notifications-tweaks** - Improve MEQ notification emails
- **b1189-meq-fix-evaluated-teachers-list-on-problem-sets** - Fix evaluated teachers list on some problem Sets
- **b1171-meq-teacher-ui-tweaks** - Various small teacher UI tweaks

## Release 2026-11-06
- **b1167-meq-admin-dashboard** - Added a new MEQ admin dashboard for managing MEQs.
- **b181-support-m4a-in-audio** - Added support for M4A audio files in the Audio response area.
- **b1180-enlarge-upload-space-in-ras** - Increased the upload space in the the Image, Code and Audio response areas.

## Release 2026-11-05

- **b1120-response-area-audio-upload** – Added an Audio response area and support for MIDI file uploads.
- **b1097-import-cases-when-no-edit-rights** – Check whether a question is locked before importing cases into it.
- **b1153-meq-teacher-notifications** – Improved teachers recap email.
- **b1157-meq-student-notifications** – Added MEQ reminder emails for students.
- **b1163-meq-autumn-2026-batch-import-2** – Added GTAs to the MEQ batch import.
- **b1175-bulk-teacher-enrolment-invalidate-fix** – Fixed a premature closure of the bulk teacher enrolment modale.
- **b1182-defer-loading-of-question-versions** – Improved performance by loading question versions only when needed.
- **b1183-tweak-prod-tasks-configuration** – Improved server reliability with memory and event loop delay monitoring.
- **b1066-increase-yarn-security** – Tightened dependency workflows for better security.

## Release 2026-10-23
- **b1154-meq-teacher-ui** - UI refresh focused on teacher flows and MEQs

## Release 2026-10-22
- **b1117-implement-dynamic-grouping** - Add dynamic grouping feature
- **b1139-students-module-progress-performances-improvements** - performances improvements when fetching students progress
- **b1140-mask-backend-error-message** - better user-facing error messages
- **b1156-rollover-meq-evaluated-teachers** - include evaluated teachers in MEQ module rollovers
- **b1165-upgrade-node** - Upgrade Node to v24.22.1
- **b1164-fix-chat-statistics-performances** - performances improvements when fetching chat statistics

## Release 2026-10-19
- **1144-mued-evaluation-functions-invalid-submissions** - fix error logging and messaging on invalid evaluation function submissions
- **1151-improve-authentication-performances** - improve performances of the authentication flow
- **b1155-improve-user-data-in-logs** - better user data in app logs

## Release 2026-10-12
- **b1141-duplicate-firebase-ids** - enforce uniqueness of authentication ids
- **b1113-split-firebase-environments** - split firebase environments
- **b1146-allow-login-link-by-email-into-fresh-account-only** - avoid email-based login into matching account
- **b1132-canvas-instructure-media-videos** - embed Cavas videos
- **b1138-evaluation-function-parameters-not-updating-on-change** - fix clearing evaluation function parameters
- **b1068-eval-function-context-support** - prepare evaluation contexts support

## Release 2026-10-02
- **b1142-duplicate-email-from-enrollment** - Better handling of duplicate emails found after user have changed their email
- **b1069-configure-panel-overhaul** - Redesigned the Response Area configure panel
- **b1134-413-set-uploads** - increased set upload size limit
- **b1130-disable-input-submit-when-check-is-disabled** - prevent submissions via keyboard when check disabled
- **b1141-duplicate-firebase-ids** - prevent duplicate authentication ids

