# Avercast SCP: Consolidated Customer Product Feedback

**Last Updated:** April 21, 2026
**Sources:** TransImpact Product Feedback Log (FB-001 through FB-197), CS Client Feedback Summary, December 2025 Sales Feedback Compilation, Functional Summary documents, internal usability sessions
**Compiled by:** Bailey O'Shea (Product Lead, Avercast SCP)

---

## How to Read This Document

Each item includes: who said it, their company, whether internal or external, the date, and a source reference. Where multiple people or sources corroborate the same feedback, all are listed. Items are grouped by feature area and sorted by signal strength (number of corroborating sources, severity, frequency).

**Source Key:**
- `[FL]` = Feedback Log (TransImpact_Product_Feedback_Log)
- `[SF]` = December 2025 Sales Feedback Compilation
- `[CS]` = CS Client Feedback Summary
- `[US]` = Internal Usability Session

---

## 1. Exception Management and Alerts

### 1.1 Proactive Exception Surfacing
**Type:** Feature Request | **Priority Signal:** Very High (6+ sources)

Users want the system to surface what needs attention rather than requiring manual hunting through spreadsheets for out-of-stocks, large orders, delayed receipts, and demand spikes.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-006, FB-012 |
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-102, FB-117 |
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-066 |
| Coastal Pet, Everlast, Woodcraft | Multiple | External | Undated | [CS] |

**Key quote (John Helms, Mar 9 2026):** Planners need a prioritized list of exceptions sorted by dollar impact of forecast error, with approve/dismiss per item. At month end, flags reset and they start fresh.

### 1.2 Planner Workbench / Exception Queue
**Type:** Feature Request | **Priority Signal:** Very High

A structured workflow for working exceptions: prioritized list, dollar-impact sorting, approve/dismiss actions, progress tracking, month-end reset.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-102, FB-117, FB-118, FB-119, FB-120 |

**Key quote:** "When I look at our screen there's no way to filter it to some form of an exception for somebody to review."

### 1.3 Dollar-Impact Weighting for Exceptions
**Type:** Feature Request | **Priority Signal:** High

Multiply forecast error by unit cost/sales price so planners sort exceptions by financial impact, not just unit variance.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-103, FB-118 |

**Key quote:** "You might have a large forecast error but it's only worth $5. Multiply the miss by some dollar figure so I can sort by dollar impact."

### 1.4 Filter Exceptions by Forecast Velocity/Profile Type
**Type:** Feature Request | **Priority Signal:** High

Allow planners to exclude smooth, low-error items from exception review queue using forecast profile types (smooth, irregular, sporadic, etc.).

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-104, FB-121 |

### 1.5 Mid-Cycle Visibility Gaps
**Type:** Pain Point | **Priority Signal:** High (3+ sources)

Monthly planning cadence is common, but users want mid-month signals when plans go off-track, including early indicators for lost sales, service risk, and budget impact.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-007, FB-008 |

### 1.6 Above/Below Forecast Tolerance Alerts (Discoverability)
**Type:** Positive + Discoverability Gap | **Priority Signal:** Medium

Alerts exist on homepage but customers are unaware. Once shown, described as a "game changer."

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-066, FB-067 |
| MaryBeth Griffith | TransImpact | Internal | Mar 5, 2026 | [FL] FB-067 |

### 1.7 Demand Planner Action Messages
**Type:** Feature Request | **Priority Signal:** Medium

Flag over-forecasting, under-forecasting, and highly volatile items so planners can quickly identify problem SKUs.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-066 |

---

## 2. Forecast Engine and Method Selection

### 2.1 Choose Method is Overwhelming (300+ Methods)
**Type:** Pain Point | **Priority Signal:** Very High (3+ internal experts)

Choose Method has 300+ options with no intuitive guidance. Near-zero Mixpanel usage confirms avoidance behavior.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-021 |
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-035 |
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-107, FB-126 |

### 2.2 RMSE-Only Method Selection
**Type:** Pain Point | **Priority Signal:** High

Engine selects best method solely by lowest RMSE, not by best-fit reasoning. Two methods can have the same score but produce widely different results.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-017, FB-022 |

**Key quote:** "We don't pick the best score based on the best reasons. We pick it based on the lowest error amount."

### 2.3 Personalities Are Outdated / Not Applicable
**Type:** Pain Point | **Priority Signal:** High

Personalities are not meaningful given advanced algorithms available. Continued prominence in UI is confusing.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-023 |

### 2.4 Custom Personalities per Forecast Velocity Type
**Type:** Feature Request | **Priority Signal:** High (2 internal experts converged independently)

Assign curated method sets to forecast profile types (smooth, irregular, sporadic, impossible) so each monthly reforecast uses group-specific methods.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-106, FB-125 |
| MaryBeth Griffith | TransImpact | Internal | Mar 5, 2026 | [FL] FB-061 |
| Zach Bunting, Michael O | Christie Digital / PCNA | External | 2025 | [FL] FB-185 |

### 2.5 Method Persistence Through Month-End Reforecast
**Type:** Feature Request | **Priority Signal:** Very High (3+ sources)

Method changes revert at month-end. Planners want a "persist forever" vs. "temporary override until next month" option.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-105, FB-114, FB-122, FB-124 |
| Brett King | Confidential | External | Mar 5, 2026 | [FL] FB-060 |
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-062 |

**Key quote (John Helms):** "It would be really nice if there would be a button that says override this forever, or only override it until next month end."

### 2.6 Saved Forecast Settings per SKU Group
**Type:** Feature Request | **Priority Signal:** High

Save different forecast settings (history periods, methods, etc.) per SKU group/category so each group persists month-to-month without manual re-entry. Direct v7.5 parity gap.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-062 |
| Brett King | Confidential | External | Mar 5, 2026 | [FL] FB-060 |

### 2.7 AI-Assisted Method Recommendation
**Type:** Feature Request | **Priority Signal:** High

Use AI to make Choose Method more intuitive; reduce cognitive load of 300+ method selection.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-029 |

### 2.8 Back-Testing Integration
**Type:** Feature Request | **Priority Signal:** High

Integrate back-testing into the forecasting workflow to validate algorithm selection before committing.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-027 |

### 2.9 Pre-Analysis Diagnostics
**Type:** Feature Request | **Priority Signal:** Medium

Unlock pre-analysis capability that exists in the engine but is not surfaced to users.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-026 |

### 2.10 Advanced Algorithms Are Confusing
**Type:** Pain Point | **Priority Signal:** Medium

Even trainer-level staff lack clarity on when and why to use advanced algorithms.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-036 |

### 2.11 Use Same Method as Last Period Option
**Type:** Feature Request | **Priority Signal:** Medium

If a forecast method worked well last month, option to re-use and review tolerance before auto-switching.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | 2025 | [FL] FB-186 |

### 2.12 Simpler Forecast Options (Last Year, Last Quarter)
**Type:** Feature Request | **Priority Signal:** Medium

For complex/unforecastable data, simple methods (last year, last quarter) provide understandable and intuitive forecasts vs. statistically accurate ones.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | 2025 | [FL] FB-187 |

---

## 3. Run Forecast Settings and UX

### 3.1 Settings Label Confusion (Run Drawer)
**Type:** Pain Point | **Priority Signal:** Very High (confirmed by 3 reviewers)

"Settings" and "Show Additional Settings" labels are confusing and overlapping. Both James and Cate navigated to the wrong area during usability testing.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-024 |
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-039 |

### 3.2 Run Settings vs. Monthly Batch Settings Disconnect
**Type:** Pain Point | **Priority Signal:** Very High (4+ sources)

Changes in the run forecast drawer do not carry through to the monthly batch job. Users must redo changes each month.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-038 |
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-114, FB-122 |
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-059 |

### 3.3 Rename Settings UI Elements
**Type:** Enhancement | **Priority Signal:** High

"Default Settings" vs. "Override" framing is clearer than current labeling. Critical before client usability testing.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-043 |
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-068 |

### 3.4 Missing Fields in Run Forecast Drawer
**Type:** Feature Request | **Priority Signal:** Medium

Number of history points and forecast horizon should be visible/editable in the run forecast drawer.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-028 |

### 3.5 Holdout % and History Periods Are Confusing
**Type:** Pain Point | **Priority Signal:** Medium

Novel concepts for users coming from Excel. Needs better in-context explanation or guided setup.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-037 |

### 3.6 Undo / Preview Before Committing Run Forecast
**Type:** Feature Request | **Priority Signal:** High (2 sources independently)

No undo exists. Planners want to see what the forecast will look like before it's applied.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-109, FB-129 |
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-054 |

### 3.7 Auto-Rerun Forecast After Single-Item Exception Approval
**Type:** Feature Request | **Priority Signal:** Medium

After overriding a forecast or history for an exception item, rerun automatically for that single item without a manual step.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-108, FB-123 |

### 3.8 Simplified Run Forecast Drawer
**Type:** Enhancement (Positive Validation) | **Priority Signal:** Medium

Redesigned drawer showing only key settings up front, with advanced options behind progressive disclosure. Validated positively by external customer.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-064 |

---

## 4. Detail Forecast Tab (Multi-SKU View)

### 4.1 Multi-SKU Detail Forecast Grid (Design B)
**Type:** Feature Request / Validated Design | **Priority Signal:** Very High (5+ independent validations)

Ability to see multiple SKUs and their forecasts on one screen, make individual month-level adjustments from a single view. Design B (standalone tab) consistently preferred.

| Who | Company | Int/Ext | Date | Source | Rating |
|-----|---------|---------|------|--------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-041, FB-055 | "Essential" |
| Daniel Campbell / Brett King | Confidential | External | Mar 5, 2026 | [FL] FB-065 | 9/10 |
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-110, FB-127 | Validated |
| Coastal Pet (via MaryBeth) | Coastal Pet | External | Mar 2, 2026 | [FL] FB-057 | N/A |

**Key quote (Cate Cullen):** "The ability to look at it and see multiple records and their forecast and their total in the application is essential."

### 4.2 Per-Row Forecast Preview (Graph Updates on Row Select)
**Type:** Feature Request | **Priority Signal:** High

Clicking a SKU row in the detail grid should refresh the summary/graph to that item only. Single horizontal line showing history then forecast going forward (v7.5 pattern).

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-111, FB-127 |

### 4.3 Stageable Adjustments (Preview Before Commit)
**Type:** Feature Request | **Priority Signal:** Medium

Make multiple changes, preview impact, then commit. No rollback after commit.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-054 |

### 4.4 Auto-Update Main Forecast Grid from Detail Tab
**Type:** Feature Request | **Priority Signal:** Medium

Adjustments in detail tab should automatically update the main forecast grid without a separate save step.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-033 |

### 4.5 Sort/Rank SKUs in Detail Grid
**Type:** Enhancement | **Priority Signal:** Low

Ability to sort SKUs top-to-bottom by value or contribution.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-032 |

### 4.6 Inline Run Forecast / Choose Method from Detail Tab
**Type:** Feature Request | **Priority Signal:** Medium

Launch a forecast run or choose method for a single selected SKU without leaving the detail view.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-052 |

### 4.7 History Context Inline or as Pop-Out
**Type:** Feature Request | **Priority Signal:** Medium

Show history inline in the detail grid so users can evaluate forecast vs. actuals without leaving the view.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-053 |

### 4.8 Exception Scanning via Detail Grid (Secondary Value)
**Type:** Positive | **Priority Signal:** Medium

Users can quickly scan for outlier months without using Event Identifier.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-056 |

---

## 5. Top-Down / Middle-Out Forecasting

### 5.1 Top-Down Forecasting Allocation
**Type:** Feature Request | **Priority Signal:** Very High (4+ sources, roadmap item)

Adjust at a parent hierarchy level (brand, product line, silhouette) and let system allocate down to component SKUs using historical demand mix percentages.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Lantic, East Point | Multiple | External | Undated | [CS] |
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-048 |
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-112, FB-128 |
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-019 |
| Carl Mangona, Curt | Training Attendees | Internal | 2025 | [FL] FB-183 |

**Key use cases cited:** Socks brand to sizes (John Helms), Atlas Roofing 5 families x 20 colors (John Helms), Coastal Pet hierarchy (Cate Cullen).

### 5.2 Middle-Out Forecasting Performance
**Type:** Pain Point | **Priority Signal:** High

Middle-out takes ~30 minutes, making it impractical for the choose method modal.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-025 |

### 5.3 Monthly Process Automation for Top-Down/Stepwise
**Type:** Pain Point | **Priority Signal:** High

Top-down/stepwise approaches can only be run manually one-off, not as part of the monthly automated process.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | Mar 2, 2026 | [FL] FB-019 |

### 5.4 Mass Top-Down Changes Are Dangerous
**Type:** Pain Point | **Priority Signal:** Medium

Rounding on slow movers and unpredictable results at scale. Top-down should be reserved for controlled hierarchy levels, not across all SKUs.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-115 |

### 5.5 Use History for Top-Down Splash Down (Toggle)
**Type:** Feature Request | **Priority Signal:** Medium

Option to use history-based distribution patterns instead of forecast-based for top-down disaggregation.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Carl Mangona, Curt | Training Attendees | Internal | 2025 | [FL] FB-183 |

---

## 6. Forecast Graph and Visualization

### 6.1 Choose Method Graph Is Unreadable
**Type:** Pain Point | **Priority Signal:** Very High

Stacked vertical lines make it impossible to evaluate the impact of a method change. v7.5 single horizontal line (history then forecast) is the gold standard.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-107, FB-126 |

**Key quote:** "I can't make heads or tails of it. What was so nice in v7 was a single line across, history then forecast going out 12 months."

### 6.2 Graph Position Preference (Data Table Over Graph)
**Type:** Client Feedback (Implemented) | **Priority Signal:** Low

Graph position moved based on client feedback that data table provides more value than graph.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Undated | Functional Summary |

### 6.3 Ability to Move Graph to Top of Page
**Type:** Feature Request | **Priority Signal:** Low

Some users want graph at the top or adjustable positioning.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | 2025 | [FL] FB-182 |

### 6.4 v7.5 Synced Multi-Panel Screens Lost in v8
**Type:** Pain Point (Architecture Constraint) | **Priority Signal:** Medium

v7.5 pop-out windows were linked; changing one updated all others. Not feasible in browser-based SaaS.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-116, FB-132 |

---

## 7. Explainability and Documentation

### 7.1 System-Generated Explanations
**Type:** Feature Request | **Priority Signal:** Very High (5+ sources)

Users want the system to explain how a number was calculated, why it changed, and what assumptions were applied.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-016 |
| Vista Higher Learning, Lantic | Multiple | External | Undated | [CS] |
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-009, FB-010 |

### 7.2 Planning Context Lost Over Time
**Type:** Pain Point | **Priority Signal:** High

One-time events (large orders, promotions, launches) get lost. Users struggle to recall why a forecast looks the way it does weeks later.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-009, FB-010 |

---

## 8. ABC Analysis

### 8.1 ABC Analysis Buried Under Run Button
**Type:** Pain Point | **Priority Signal:** High (2+ sources, client-confirmed)

Hard to discover. Should be a standalone left-nav item under Demand Planning.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-034, FB-044, FB-045 |

### 8.2 ABC Analysis Multi-Division Regression from v7.5
**Type:** Pain Point (Regression) | **Priority Signal:** High

In v7.5: 3 button clicks to run ABC across multiple divisions. In v8: requires manual filter-run-filter-run cycles per division.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-040 |

### 8.3 Configurable Batch Job Groups (Preset Filter + Action)
**Type:** Feature Request | **Priority Signal:** Medium

Preset filter + action (forecast run, ABC analysis) + settings, executable in one click. Eliminates repetitive monthly workflows.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-046 |

---

## 9. Filtering

### 9.1 Advanced Filter Operators (Contains, Does Not Contain, Less Than)
**Type:** Feature Request | **Priority Signal:** Very High (10/10 rating)

| Who | Company | Int/Ext | Date | Source | Rating |
|-----|---------|---------|------|--------|--------|
| Ky Harrison | Confidential | External | Feb 3, 2026 | [FL] FB-077 | 10/10 |
| Daniel Campbell (Carl Mangona) | Confidential | External | Jan 29, 2026 | [FL] FB-072 | N/A |

**Key quote (Ky Harrison):** "Advanced filtering, no doubt. 10, 100%. This is a much more elegant solution to what I was wishing for with wildcards."

### 9.2 Import/Paste SKU List into Filter
**Type:** Feature Request | **Priority Signal:** Very High (2 external customers, 9-10/10)

Copy-paste a list of SKUs into the filter instead of selecting one-by-one.

| Who | Company | Int/Ext | Date | Source | Rating |
|-----|---------|---------|------|--------|--------|
| Ky Harrison | Confidential | External | Feb 3, 2026 | [FL] FB-078 | 9/10 |
| Daniel Campbell (Carl Mangona) | Confidential | External | Jan 29, 2026 | [FL] FB-071 | N/A |
| Kristine Gallagher | Coastal Pet | External | 2025 | [FL] FB-153 | N/A |

### 9.3 Saved Filters Work Well (Positive)
**Type:** Positive | **Priority Signal:** N/A

Daily use, works well. Core workflow infrastructure.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel Campbell (Carl Mangona) | Confidential | External | Jan 29, 2026 | [FL] FB-069 |

### 9.4 Filter Sharing Between Users
**Type:** Feature Request | **Priority Signal:** Medium

Direct-share saved filters with specific colleagues (not global publish).

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Ky Harrison | Confidential | External | Feb 3, 2026 | [FL] FB-080 |

### 9.5 ABC Code Multi-Select Bug
**Type:** Bug | **Priority Signal:** High

After latest update, can only select one ABC code at a time.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Ky Harrison | Confidential | External | Feb 3, 2026 | [FL] FB-074 |

### 9.6 Location Filter Clears Item Search
**Type:** Pain Point | **Priority Signal:** Medium

Changing location filter clears the item/SKU search term, forcing re-entry.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Ky Harrison | Confidential | External | Feb 3, 2026 | [FL] FB-075 |

### 9.7 Enter Key Behavior Inconsistent Across Modules
**Type:** Bug | **Priority Signal:** Medium

In Demand Forecasting, Enter clears the search field. In Manage Items, nothing happens until Enter is pressed.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Ky Harrison | Confidential | External | Feb 3, 2026 | [FL] FB-076 |

### 9.8 Parent-Child Item Filtering
**Type:** Feature Request | **Priority Signal:** Medium

See all finished goods affected by a raw material when a supplier delay is reported.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Ky Harrison | Confidential | External | Feb 3, 2026 | [FL] FB-081 |

### 9.9 Advanced Filter Groups (AND/OR Nesting)
**Type:** Feature Request | **Priority Signal:** Low-Medium

Nested filter concept validated at lower priority than import list or basic operators.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel Campbell (Carl Mangona) | Confidential | External | Jan 29, 2026 | [FL] FB-073 |

### 9.10 Filter Panel Customization (Reorder, Show/Hide)
**Type:** Enhancement | **Priority Signal:** Low-Medium (mixed ratings)

| Who | Company | Int/Ext | Date | Source | Rating |
|-----|---------|---------|------|--------|--------|
| Daniel Campbell (Carl Mangona) | Confidential | External | Jan 29, 2026 | [FL] FB-070 | Useful |
| Ky Harrison | Confidential | External | Feb 3, 2026 | [FL] FB-079 | 5/10 |

### 9.11 Filter Not Clearing Across Pages (Bug)
**Type:** Bug | **Priority Signal:** Medium

Saved filter applied to planned orders does not clear across all pages when removed.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Carl Mangona | Polytek | External | 2025 | [FL] FB-161 |
| Richard David, Andrew Gensel | Reliable Parts | External | 2025 | [FL] FB-146 |

### 9.12 Filter by Brand / Product Group (SKU Type Separation)
**Type:** Pain Point | **Priority Signal:** Medium

Need to filter out supply SKUs on demand screen and vice versa due to SKU/Location dynamic.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Fabio Argueta | Aterian | External | 2025 | [FL] FB-135 |

---

## 10. Analytics and Reporting

### 10.1 Inventory Analytics (Units, Dollars, WOS, Turns)
**Type:** Feature Request | **Priority Signal:** Very High (3+ external clients)

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Coastal Pet, Everlast, Woodcraft | Multiple | External | Undated | [CS] |

### 10.2 Power BI-Ready Data Models to Replace SQL Extracts
**Type:** Feature Request | **Priority Signal:** High (migration blocker)

Loss of SQL extracts is a blocking issue for V8 migration.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| East Point, Woodcraft, Vista Higher Learning | Multiple | External | Undated | [CS] |

### 10.3 Automated Executive and S&OP Dashboards
**Type:** Feature Request | **Priority Signal:** Medium

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Coastal Pet, East Point | Multiple | External | Undated | [CS] |

### 10.4 Role-Based Analytics Access
**Type:** Feature Request | **Priority Signal:** Medium

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Parker Meggitt, Woodcraft | Multiple | External | Undated | [CS] |

### 10.5 Backorder and Negative Inventory Visibility
**Type:** Feature Request | **Priority Signal:** Medium

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Parker Meggitt | Parker Meggitt | External | Undated | [CS] |

### 10.6 Forecast Accuracy at Flexible Ranges (Not Just Last Month)
**Type:** Feature Request | **Priority Signal:** Medium

Customers doing buys more than a month in advance want 3-month, 90-day accuracy views.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Jason | EastPoint Sports | External | 2025 | [FL] FB-181 |

---

## 11. Scenario Planning

### 11.1 Explainable Scenario Planning with Tradeoff Visibility
**Type:** Feature Request | **Priority Signal:** Very High (4+ sources)

Multiple options with clear tradeoffs (inventory, spend, service level), not a single "best answer."

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-015 |
| Coastal Pet, VIS/Sunnex | Multiple | External | Undated | [CS] |

### 11.2 Long-Range (18+ Month) Growth/Decline Scenarios
**Type:** Feature Request | **Priority Signal:** Medium

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Lantic | Lantic | External | Undated | [CS] |

### 11.3 Event-Based Scenarios (Tariffs, Market Shocks)
**Type:** Feature Request | **Priority Signal:** Medium

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Lantic, VIS/Sunnex | Multiple | External | Undated | [CS] |

### 11.4 Impact-Aware Recommendations (Change Safety Stock, See Impact)
**Type:** Feature Request | **Priority Signal:** High (multi-source)

When changing safety stock, forecast, or replenishment rules, see immediate cost/service/inventory impact.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-013 |

### 11.5 What-If Increase by %
**Type:** Feature Request | **Priority Signal:** Low

Simulate increase in demand, safety stock, safety time by percentage.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| SP Overview Attendee | Training | Internal | 2025 | [FL] FB-152 |

### 11.6 Price Elasticity / Price-Volume Scenario Planning
**Type:** Feature Request | **Priority Signal:** Medium

Input a sales price and see how demand algorithms respond to price changes.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Fabio Argueta | Confidential | External | Jun 25, 2025 | [FL] FB-101 |

---

## 12. S&OP

### 12.1 Centralized S&OP Module to Replace Spreadsheets
**Type:** Feature Request | **Priority Signal:** High

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Oxbo, Coastal Pet, VIS/Sunnex | Multiple | External | Undated | [CS] |

### 12.2 Executive-Level S&OP Views with Auditability
**Type:** Feature Request | **Priority Signal:** Medium

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| East Point, Parker Meggitt | Multiple | External | Undated | [CS] |

### 12.3 ERP-Aligned S&OP Workflows
**Type:** Feature Request | **Priority Signal:** Medium

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Parker Meggitt, VIS/Sunnex | Multiple | External | Undated | [CS] |

### 12.4 Cross-Domain Manual Balancing Is Still Heavy
**Type:** Pain Point | **Priority Signal:** High

Balancing demand, inventory, safety stock, replenishment, and budget is still largely manual and review-heavy.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-011 |

---

## 13. Forecast Segmentation

### 13.1 ABC/XYZ-Style Forecast Segmentation
**Type:** Feature Request | **Priority Signal:** High (multi-source)

Decide where human effort is required and tune safety stock/forecasting approach by SKU behavior.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-014 |

---

## 14. New Item / Lifecycle Forecasting

### 14.1 New Item / Lifecycle Forecasting Tools
**Type:** Feature Request | **Priority Signal:** High

Volatile markets and SKU churn break historical models.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Lantic, Christie Digital, Everlast | Multiple | External | Undated | [CS] |

### 14.2 Forecast Suppression / Exclusion for Obsolete SKUs
**Type:** Feature Request | **Priority Signal:** Medium

Phantom or obsolete SKUs create "ghost forecasts" and bad POs.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Everlast, Yamamotoyama | Multiple | External | Undated | [CS] |

---

## 15. Item Navigation and Workspace

### 15.1 Configurable Tree Structure in Item List
**Type:** Feature Request | **Priority Signal:** High ("everyone asks for this")

Expandable tree: product line > SKU > location with persistent save. Click through to see totals at each level.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-047 |

### 15.2 Hierarchy Changes Cascade Down and Roll Up
**Type:** Feature Request | **Priority Signal:** High

Changes at a higher hierarchy level cascade down automatically.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-048 |

### 15.3 Resizable Item List Panel
**Type:** Feature Request | **Priority Signal:** Medium ("everyone asks for that")

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-049 |

### 15.4 Stocking Locations Cluttering Forecast Workspace
**Type:** Pain Point | **Priority Signal:** Medium

Planners should only see forecast/channel locations, not stocking locations.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-113, FB-131 |

### 15.5 Channel / Group Forecasting Architecture
**Type:** Feature Request (Foundational) | **Priority Signal:** High

Forecasts should be created at channel-location-item level and roll up to stocking location. Foundation for exception workflow and top-down.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| John Helms | TransImpact | Internal | Mar 9, 2026 | [FL] FB-130 |

### 15.6 Page Visibility / Layout Issues
**Type:** Pain Point | **Priority Signal:** Low

Screen changes and moves; not all relevant information is visible. Can't resize. Layout inconsistent across browsers/resolutions.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | 2025 | [FL] FB-189 |

---

## 16. Data Streams

### 16.1 Published Planning Forecast Stream
**Type:** Feature Request | **Priority Signal:** Medium

Separate stream so demand planners can stage changes before pushing to supply/inventory planning.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-050 |

### 16.2 Data Stream Manipulation (Combine, Multiply, Transform)
**Type:** Feature Request | **Priority Signal:** Medium

Combine or multiply streams to create derived forecast streams (e.g., price x units = revenue).

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cate Cullen | TransImpact | Internal | Mar 2, 2026 | [FL] FB-051 |

---

## 17. Data Management and Integrations

### 17.1 Data Validation and Hygiene Overhead
**Type:** Pain Point | **Priority Signal:** High

Manual checking of mappings, attributes, and source data before forecasts can be trusted. Elevated during ERP transitions.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Clients | Multiple | External | Dec 2025 | [SF], [FL] FB-004, FB-005 |

### 17.2 v8 Import Is Unusable (Migration Blocker)
**Type:** Pain Point (Regression) | **Priority Signal:** Very High

Client still going back to 7.5 to use the import functionality.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| VIS (via Cate Cullen) | VIS | External | Mar 2, 2026 | [FL] FB-058 |

### 17.3 Freeze Forecast Does Not Persist Through Monthly Roll
**Type:** Pain Point (v7.5 Regression) | **Priority Signal:** High

Freeze only works during manual one-off runs, not the scheduled monthly reforecast.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel Campbell | Confidential | External | Mar 5, 2026 | [FL] FB-059 |

### 17.4 Quarterly Freeze for Budget/Sales Review
**Type:** Feature Request | **Priority Signal:** Medium

Freeze forecast for a full quarter to support quarterly budget discussions before updating methods.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel Campbell (for Sarah) | Confidential | External | Mar 5, 2026 | [FL] FB-063 |

### 17.5 Zero Out Date Range (Not Full Year Only)
**Type:** Pain Point | **Priority Signal:** Low

Cannot select a specific date range to zero out; currently always full year.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| MaryBeth Griffith | TransImpact | Internal | 2025 | [FL] FB-169 |

---

## 18. Supply Planning: Disruption / Peak Planning

### 18.1 Feature Naming: "Peak Planning" Not "Holiday Planning"
**Type:** Enhancement | **Priority Signal:** Medium

Covers CNY, promotions, port disruptions, weather. "Severity" should be "Impact Level."

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Slugger Barber, Zack Bunting, Larisa Colella | PCNA | External | Jul 10, 2025 | [FL] FB-083, FB-088 |

### 18.2 Region/Country Bulk Supplier Selection
**Type:** Feature Request | **Priority Signal:** High (2 separate customers)

Select all suppliers from a region/country at once for CNY or similar events.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Larisa Colella | PCNA | External | Jul 10, 2025 | [FL] FB-084 |
| Fabio Argueta | Confidential | External | Jun 25, 2025 | [FL] FB-096 |

### 18.3 Per-Supplier Override (Prior/Post Weeks, Impact Level)
**Type:** Feature Request | **Priority Signal:** High

Edit per-supplier settings after initial event setup because supplier recovery periods vary.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Larisa Colella | PCNA | External | Jul 10, 2025 | [FL] FB-085 |

### 18.4 Disruption Event Should Drive Supply Plan Changes
**Type:** Feature Request | **Priority Signal:** High

Event should push/pull planned orders and surface alerts showing what needs attention.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Zack Bunting | PCNA | External | Jul 10, 2025 | [FL] FB-086 |

### 18.5 Impact Display in Units and Containers (Not Just Cost)
**Type:** Feature Request | **Priority Signal:** Medium

Planners operate in units and containers for day-to-day ordering decisions.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Zack Bunting, Larisa Colella | PCNA | External | Jul 10, 2025 | [FL] FB-087 |

### 18.6 Calendar View with Color Coding and Export
**Type:** Feature Request | **Priority Signal:** Medium

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Zack Bunting | PCNA | External | Jul 10, 2025 | [FL] FB-089 |

### 18.7 Planning Calendar Beyond Disruption Events
**Type:** Feature Request (Future) | **Priority Signal:** Low

Calendarize the full monthly planning process; helps planners track cycle progress.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Zack Bunting | PCNA | External | Jul 10, 2025 | [FL] FB-090 |

### 18.8 AI-Suggested Event Presets by Supplier Country
**Type:** Feature Request (Future) | **Priority Signal:** Low

System detects supplier country and suggests relevant holiday events.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Fabio Argueta, Jake | Confidential | External | Jun 25, 2025 | [FL] FB-093 |

### 18.9 Per-Supplier Last Order Date (Editable)
**Type:** Feature Request | **Priority Signal:** Medium

Vendors provide ex-factory dates individually; system-calculated dates from lead times are insufficient.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Jake | Confidential | External | Jun 25, 2025 | [FL] FB-094 |

### 18.10 Variable Lead Times by Season
**Type:** Feature Request | **Priority Signal:** Medium

Fixed single lead time is insufficient (e.g., 75 days in season, 30 days off-season).

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Jake | Confidential | External | Jun 25, 2025 | [FL] FB-095 |

### 18.11 Disruption Alert Flag on Supply Planning Screens
**Type:** Feature Request | **Priority Signal:** Medium

Planners need to see which items/periods are affected by an active event while working.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Fabio Argueta | Confidential | External | Jun 25, 2025 | [FL] FB-097 |

### 18.12 Connect Demand Event Planner and Supply Disruption Planner
**Type:** Feature Request (Future) | **Priority Signal:** Medium

Same occurrence (e.g., Prime Day, CNY) creates both a demand uplift and a supply disruption. Should not require two separate events.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Jake | Confidential | External | Jun 25, 2025 | [FL] FB-098 |

### 18.13 Location-Level Disruption Events
**Type:** Feature Request (Validated) | **Priority Signal:** Medium

Warehouse flood blocked outbound shipments. Location scope in event setup validated.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Jake | Confidential | External | Jun 25, 2025 | [FL] FB-099 |

### 18.14 Overall Disruption Planning Design Validation
**Type:** Positive | **Priority Signal:** N/A

Rated 7-7.5/10 by PCNA. "I've not used a tool that's even broached where you're attempting to go." Strong positive from Fabio's team as well.

| Who | Company | Int/Ext | Date | Source | Rating |
|-----|---------|---------|------|--------|--------|
| Larisa Colella, Zack Bunting | PCNA | External | Jul 10, 2025 | [FL] FB-091 | 7-7.5/10 |
| Fabio Argueta, Jake | Confidential | External | Jun 25, 2025 | [FL] FB-100 | Strong positive |

---

## 19. Supply Planning: Other

### 19.1 Warehouse Transfers / Fair Share (Migration Blocker)
**Type:** Pain Point / Feature Request | **Priority Signal:** High

Determine how many goods each branch/warehouse gets while keeping DC minimums. Holding back migration to v8.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Richard David, Andrew Gensel | Reliable Parts | External | 2025 | [FL] FB-137 |

### 19.2 Run Order Plan Needs Protection
**Type:** Pain Point | **Priority Signal:** Medium

No warning when clicking button; accidentally triggered during training, causing data misalignment.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Training Attendee | TransImpact | Internal | 2025 | [FL] FB-143 |

### 19.3 Flag Items to Exclude from Order Plan Run
**Type:** Feature Request | **Priority Signal:** Medium

Flag items to ensure order plan does not update them unintentionally.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Training Attendee | TransImpact | Internal | 2025 | [FL] FB-144 |

### 19.4 Past Due Scheduled Receipts Detail
**Type:** Feature Request | **Priority Signal:** Low

Alert-specific export to understand which suppliers are involved.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Training Attendee | TransImpact | Internal | 2025 | [FL] FB-138 |

### 19.5 Order Optimizer Period Detail
**Type:** Feature Request | **Priority Signal:** Low

See total cost and qty for the selected period easily.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Training Attendee | TransImpact | Internal | 2025 | [FL] FB-139 |

### 19.6 Auto-Release for Order Optimizer
**Type:** Feature Request | **Priority Signal:** Medium

Eliminate repetitive manual release workflow.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Training Attendee | TransImpact | Internal | 2025 | [FL] FB-140 |

### 19.7 Dependent Demand Concept Is Confusing
**Type:** Pain Point | **Priority Signal:** Low

Customer-to-warehouse meaning not intuitive; required extra explanation in training.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Training Attendee | TransImpact | Internal | 2025 | [FL] FB-142 |

### 19.8 Supply KPI Equivalent to Demand's Forecast Accuracy
**Type:** Feature Request | **Priority Signal:** Low

Wanting a singular success metric for supply planning.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Carl Mangona | Polytek | External | 2025 | [FL] FB-160 |

### 19.9 Safety Stock Variability Based on History or Forecast
**Type:** Feature Request | **Priority Signal:** Low

More dynamic safety stock levers.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang | TransImpact | Internal | 2025 | [FL] FB-188 |

### 19.10 Country of Origin / Supplier Info for Disruption Planning
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Clarence | Belt Power | External | 2025 | [FL] FB-141 |

---

## 20. Demand Forecasting: Other

### 20.1 Forecast Consumption (Rolling Forward)
**Type:** Feature Request | **Priority Signal:** Low

If 75 of 100 sold, roll 25 to the next period.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Clarence | Belt Power | External | 2025 | [FL] FB-147 |

### 20.2 Constrained Forecast Based on Shortages
**Type:** Feature Request | **Priority Signal:** Medium

Take raw adjusted forecast and constrain it based on available inventory/shortages.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Fabio Argueta | Aterian | External | 2025 | [FL] FB-133 |

### 20.3 Apply Algorithms to Adjusted (Not Historical) Forecast
**Type:** Pain Point | **Priority Signal:** Medium

History isn't representative of current state; need to forecast based on understanding of reality, not history.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Fabio Argueta | Aterian | External | 2025 | [FL] FB-134 |

### 20.4 "Hands Off" Forecasting for Single-Planner Teams
**Type:** Feature Request | **Priority Signal:** Medium

Seeing large swings that "don't pass the smell test" during POC. Only one demand planner; no time to check every item.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Garrett | Cozy Earth | External | 2025 | [FL] FB-136 |

### 20.5 Lost Sales Reporting
**Type:** Feature Request | **Priority Signal:** Low

True sales + invoice history, not just invoice sales.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Garrett | Cozy Earth | External | 2025 | [FL] FB-150 |

### 20.6 SKU Demand Variability (Distributor Channel)
**Type:** Pain Point | **Priority Signal:** Medium

Can't distinguish one-off vs. repeat demand from distributors without end-user visibility.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Larisa Colella | PCNA | External | Jul 10, 2025 | [FL] FB-092 |

### 20.7 MTD Sales in Grid (Not Just SKU Info Panel)
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| James Vogelgesang / Multiple | TransImpact | Internal | 2025 | [FL] FB-190 |

---

## 21. Comments

### 21.1 View All Comments Option
**Type:** Feature Request | **Priority Signal:** Medium

View all comments on grid without selecting all items in the item selector.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Kristine, Amber, Brittney (via MaryBeth) | Coastal Pet | External | 2025 | [FL] FB-163 |

### 21.2 Comment Association to Category
**Type:** Feature Request | **Priority Signal:** Low

Comments by category rather than date or SKU/Location.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| MaryBeth Griffith | TransImpact (re: Reliable Parts, PCNA) | Internal | 2025 | [FL] FB-165 |

---

## 22. Sales Forecasting

### 22.1 Sales Forecasting Comments
**Type:** Feature Request | **Priority Signal:** Low

Comments feature in Sales Forecasting like Demand Planning and Supply Planning have.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Greg Herman, Nicole Hill | EastPoint Sports | External | 2025 | [FL] FB-156 |

### 22.2 Set Budgets with Over-Budget Indication
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Zach Bunting | PCNA | External | 2025 | [FL] FB-157 |

### 22.3 Before/After Values (Delta) in Audit Log
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Greg Herman, Nicole Hill | EastPoint Sports | External | 2025 | [FL] FB-155 |

### 22.4 Live Shipments + Orders Visibility
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Dan Wirick | Rahr | External | 2025 | [FL] FB-154 |

---

## 23. Multicurrency
**Type:** Pain Point | **Priority Signal:** Medium

Exporting to Excel for USD-CAD conversions. Need toggle between currencies in analytics and Open To Buy reporting. Spending several days per month on this analysis.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Zach Bunting | PCNA | External | 2025 | [FL] FB-148 |

---

## 24. Audit Log

### 24.1 Represent Changes to Nightly Process
**Type:** Feature Request | **Priority Signal:** Low

Understand when changes have been applied to nightly processes.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Richard David, Andrew Gensel | Reliable Parts | External | 2025 | [FL] FB-145 |

---

## 25. KPIs

### 25.1 On Track to Sales MTD
**Type:** Feature Request | **Priority Signal:** Low

Are we on track or lagging to forecast with sales on a given day?

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| DP Overview Attendee | Training | Internal | 2025 | [FL] FB-149 |

### 25.2 Hits by Customer KPI
**Type:** Feature Request | **Priority Signal:** Low

1 customer ordering 1000 vs. 1000 customers ordering 1 mean different things.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| DP Overview Attendee | Training | Internal | 2025 | [FL] FB-151 |

### 25.3 Fill Rate
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Dan Wirick | Rahr | External | 2025 | [FL] FB-158 |

---

## 26. SKU Information Panel

### 26.1 Individual SKU View in Multi-Select
**Type:** Feature Request | **Priority Signal:** Low

Drop-down to see individual SKU info/edit ABC code rather than blanket "multiple selected."

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| MaryBeth Griffith | TransImpact | Internal | 2025 | [FL] FB-164 |

### 26.2 Open Sales Order Count with Hyperlink
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| MaryBeth Griffith (re: Sunbum) | TransImpact | Internal | 2025 | [FL] FB-167 |

---

## 27. Help Documentation and Onboarding

### 27.1 Reset Product Fruit Tours
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Adeline Dascoli | Barentz | External | 2025 | [FL] FB-175 |

### 27.2 Bolt Help Documentation Available to Customers
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Christopher Jue | Green Circle Salons | External | 2025 | [FL] FB-176 |

### 27.3 Best Practices for Margin Protection
**Type:** Feature Request | **Priority Signal:** Low

Guardrails and audit timelines to protect margins.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel M | TransImpact | Internal | 2025 | [FL] FB-191 |

---

## 28. Bolt (AI Assistant)

### 28.1 Bolt Auto-Act on Scheduled Report Data
**Type:** Feature Request | **Priority Signal:** Low

Can Bolt take data from a scheduled report and automatically act on it?

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Danny C | TransImpact | Internal | 2025 | [FL] FB-171 |

### 28.2 Train Bolt on Custom Vernacular
**Type:** Feature Request | **Priority Signal:** Low

Map custom terms (e.g., "cost" = "Total Billed Amount").

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Danny C | TransImpact | Internal | 2025 | [FL] FB-172 |

### 28.3 Customer Workshop for Bolt Use Cases
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Danny C | TransImpact | Internal | 2025 | [FL] FB-173 |

---

## 29. PSI / Parcel (Non-SCP)

### 29.1 Historical Savings/Value Compilation
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Cliff Straub | Washington Penn / Audia Group | External | 2025 | [FL] FB-170 |

### 29.2 Relative Date Selection on PSI Homepage
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Customers | Multiple | External | 2025 | [FL] FB-178 |

### 29.3 PowerBI Date Selection Synced with Angular Homepage
**Type:** Pain Point | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Multiple Customers | Multiple | External | 2025 | [FL] FB-179 |

### 29.4 KPI Card Customization on PSI Homepage
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Adeline Dascoli | Barentz | External | 2025 | [FL] FB-180 |

### 29.5 Additional Handling Report (Non-Corrugated)
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Danny C | TransImpact | Internal | 2025 | [FL] FB-177 |

### 29.6 Tribal Areas in Parcel Margin Analysis
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Danny C | TransImpact | Internal | 2025 | [FL] FB-174 |

---

## 30. Scheduled Reports and Alerts (Cross-Module)

### 30.1 Rolling Date Range for Scheduled Reports
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel M | TransImpact | Internal | 2025 | [FL] FB-193 |

### 30.2 Set Specific Dates/Times for Report Runs
**Type:** Pain Point | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel M | TransImpact | Internal | 2025 | [FL] FB-194 |

### 30.3 Sort Column Selection for Reports
**Type:** Feature Request | **Priority Signal:** Low

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel M | TransImpact | Internal | 2025 | [FL] FB-195 |

### 30.4 Non-Owner Alert Creation
**Type:** Feature Request | **Priority Signal:** Low

Users without "Owner" role should be able to create alerts for themselves.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel M | TransImpact | Internal | 2025 | [FL] FB-192 |

### 30.5 Actionable Insights Notification (Bolt-Powered)
**Type:** Feature Request | **Priority Signal:** Low

Notify users of top actionable savings opportunities via scheduled email.

| Who | Company | Int/Ext | Date | Source |
|-----|---------|---------|------|--------|
| Daniel M | TransImpact | Internal | 2025 | [FL] FB-197 |

---

## 31. Positive Signals (Strengths to Reinforce)

| Signal | Who | Company | Date | Source |
|--------|-----|---------|------|--------|
| Forecasting is the "first domino" driving all downstream decisions | Multiple Clients | Multiple | Dec 2025 | [SF], [FL] FB-001 |
| Avercast perceived as a connected planning system, not isolated tools | Multiple Clients | Multiple | Dec 2025 | [SF], [FL] FB-002 |
| Large SKU counts and irregular demand handled well vs. spreadsheets | Multiple Clients | Multiple | Dec 2025 | [SF], [FL] FB-003 |
| "I love 8" (daily user, senior buyer) | Brittney Frank | Coastal Pet | 2025 | [FL] FB-162 |
| Disruption planning design has no competitor equivalent | Zack Bunting | PCNA | Jul 10, 2025 | [FL] FB-091 |
| Above/below forecast tolerance alerts are a "game changer" | Daniel Campbell | Confidential | Mar 5, 2026 | [FL] FB-067 |
| Detail forecast tab concept "essential" | Cate Cullen | TransImpact | Mar 2, 2026 | [FL] FB-055 |
| Detail forecast tab rated 9/10 | Daniel Campbell, Brett King | Confidential | Mar 5, 2026 | [FL] FB-065 |
| Saved filters used daily and work well | Daniel Campbell (Carl Mangona) | Confidential | Jan 29, 2026 | [FL] FB-069 |

---

## Appendix: Feedback Source Index

| Source | Date | Type | Entries |
|--------|------|------|---------|
| December 2025 Sales Feedback Compilation | Dec 2025 | External aggregate | FB-001 through FB-016 |
| CS Client Feedback Summary | Undated (2024-2025) | External aggregate | CS doc |
| Usability Session: James Vogelgesang | Mar 2, 2026 | Internal | FB-017 through FB-033 |
| Usability Session: Cate Cullen | Mar 2, 2026 | Internal | FB-034 through FB-057 |
| Customer Session: Daniel Campbell / Brett King | Mar 5, 2026 | External | FB-059 through FB-068 |
| Customer Session: Daniel Campbell (Carl Mangona) | Jan 29, 2026 | External | FB-069 through FB-073 |
| Customer Session: Ky Harrison | Feb 3, 2026 | External | FB-074 through FB-082 |
| Customer Session: PCNA (Slugger, Zack, Larisa) | Jul 10, 2025 | External | FB-083 through FB-092 |
| Customer Session: Fabio / Jake | Jun 25, 2025 | External | FB-093 through FB-101 |
| Usability Session: John Helms | Mar 9, 2026 | Internal | FB-102 through FB-132 |
| Bailey Product Feedback Collection | 2025 | Mixed | FB-133 through FB-170 |
| Danny C Feedback Collection | 2025 | Mixed | FB-171 through FB-180 |
| James Vogelgesang Feedback Collection | 2025 | Mixed | FB-181 through FB-190 |
| Daniel M Feedback Collection | 2025 | Internal | FB-191 through FB-197 |
