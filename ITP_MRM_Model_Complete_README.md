# ITP MRM Model: Flow and Function Guide

This guide explains the features and business purpose of the functions in [`itp_mrm_model.py`](./itp_mrm_model.py). It is written for readers who want to understand both the data processing and the room-pricing decisions the model is intended to support.

## What the model does

At a high level, the code prepares reservation and shop-rate history, maps rooms into standard and premium room-pool/bed-type alternatives, removes unsuitable reservation observations, and estimates how observed bookings relate to relative room prices and other choice conditions. Its choice-model output includes average rate/share comparisons and parameter estimates, separated into retail-tied and non-retail segments.

The function names and inputs show two connected layers:

1. **Snowpark preparation and pricing-history features** — reads and shapes property, reservation, shop-rate, season, event, room-pool, and configuration data.
2. **Pandas/SciPy choice modeling** — converts prepared observations into alternatives, estimates multinomial-logit coefficients, and derives expected utilities and forecast booking shares.

The file does **not** contain one orchestration function that calls every preparation function in sequence. The diagram below is a conceptual data flow inferred from the functions' inputs and outputs. A caller or external workflow must connect the preparation steps and pass the resulting model-ready dataframe to `run_cp_process`.

## End-to-end conceptual flow

![ITP MRM data-preparation and choice-model flow](./itp_mrm_model_flow.svg)

**Reading the diagram:** The upstream functions produce reusable dataframes; the diagram groups them by the data they prepare rather than asserting a complete function-call sequence. `mdc_data_preprocess` produces a Snowpark dataframe, while `MDC_MODEL` expects a pandas dataframe with the columns used by its methods. The conversion and any orchestration between these stages are the responsibility of the calling workflow.

## Function-by-function guide

### Shared logging and exceptions

| Function or class | What it does | Why it is needed |
|---|---|---|
| [`log_time`](./itp_mrm_model.py#L42) | Decorator that times the wrapped function and logs its name, elapsed time, and returned value. | Helps operators see which preparation step is slow and inspect its output while tracing a run. |
| [`NoDataToProcess`](./itp_mrm_model.py#L53) | Exception type used when required property/configuration/reference inputs are absent. | Distinguishes missing prerequisites from later processing failures. |
| [`failedToProcess`](./itp_mrm_model.py#L56) | Exception type used for certain required source-data failures. | Signals that the run cannot proceed because a required dataset is unavailable. |

### Data extraction and pricing-history preparation

| Function | What it does | Business need |
|---|---|---|
| [`get_data`](./itp_mrm_model.py#L60) | Reads property setup, reservation history, shop rates, room-pool collection definitions, inventory details, events, rate qualification, seasons, retail-segment indicators, and JSON configuration from Snowflake/staging. Applies property/date filters, normalizes selected columns, and returns Snowpark dataframes plus configuration converted to pandas data. | Gathers the facts and business controls needed to compare what guests booked with what room rates were available. Raises exceptions when required data is missing. |
| [`get_dow_profile`](./itp_mrm_model.py#L272) | Selects each property's day-of-week profile. | Supports weekday/weekend classification because demand and rates may differ by day type. |
| [`get_standard_room_pool`](./itp_mrm_model.py#L278) | Selects the lowest-ordered room-pool collection marked as the benchmark for each property and returns it as the standard room pool. | Establishes the baseline room category against which premium room rates can be compared. |
| [`cp_obtain_room_pool_premiums`](./itp_mrm_model.py#L308) | Joins room-pool definitions to bed types and shop availability, identifies properties with a standard benchmark and multiple collection/bed-type combinations, and returns eligible premium-room-pool rows plus failure reasons for ineligible properties. | Defines the room alternatives whose premiums the model can evaluate, and prevents properties without a usable baseline/alternative setup from being modeled as if they were eligible. |
| [`create_mrdw_res_hist`](./itp_mrm_model.py#L440) | Normalizes reservation fields, consolidates stay-night rows, keeps actual (non-cancelled) stays, attaches rate-program qualification, and groups contiguous stay segments when dates, room pool, room count, or rate-program characteristics change. Returns consolidated reservation records with total revenue, length of stay, arrival date, room count, and day of week. | Converts operational reservation detail into comparable booking observations while preserving meaningful changes during a stay. |
| [`summarize_marsha_shops`](./itp_mrm_model.py#L696) | Aligns shop rates with room-pool/bed-type setup, seasons, booking dates, and day profiles. Derives standard and premium rates, closure flags, premium differentials, percentile bounds, imputed benchmark values, average shop-rate datasets, and room-pool rate availability. | Reconstructs the price/availability choices a guest could have seen, including a standard benchmark, to compare against actual bookings and handle sparse shop observations. |

### Reservation filtering and commercial metrics

| Function | What it does | Business need |
|---|---|---|
| [`outlier_exclusion`](./itp_mrm_model.py#L1077) | Removes invalid/cancelled or too-small reservation records; adds retail, event, season, and room-pool context; calculates booking rates; estimates booking-weighted rate bounds by property/season/room pool/retail status; and returns filtered records plus the bounds used. | Reduces the influence of invalid records and extreme rates so estimated guest price response is based on credible booking observations. |
| [`cp_output_discount_factors`](./itp_mrm_model.py#L1258) | Joins filtered bookings to premium benchmark shop rates. Calculates booking revenue relative to benchmark retail revenue as a discount factor, and calculates the fraction of bookings marked retail by property, season, and weekday/weekend. | Summarizes realized pricing versus benchmark and the retail/non-retail booking mix for commercial reporting or downstream pricing logic. |
| [`mdc_data_preprocess`](./itp_mrm_model.py#L1304) | Checks room-pool/bed-type combinations against shop data; pivots rates, differences, and closure flags into alternative-specific columns; filters reservations by the requested retail status; joins booking observations to shop features; and adds baseline bed type and coefficient bounds. Returns model-ready Snowpark data. | Creates a consistent choice-model training table in which each booking can be compared with the set of room alternatives and their observed prices/availability. |

### Choice model and outputs

| Function or method | What it does | Business need |
|---|---|---|
| [`MDC_MODEL.__init__`](./itp_mrm_model.py#L1481) | Stores the prepared pandas input, saves average shop rates by alternative, reads property and coefficient-bound values, and initializes model-result fields. | Establishes the model's working data and state for separate retail/non-retail model runs. |
| [`MDC_MODEL._mdc_modify_rates`](./itp_mrm_model.py#L1509) | Applies the configured upgrade logic to alternative price columns when the stayed room is a higher premium category than the booked category (for matching bed types). | Represents an upgrade in the choice alternatives so upgraded stays are treated consistently in the model's rate features. |
| [`MDC_MODEL.utility_calc`](./itp_mrm_model.py#L1530) | Calculates alternative utility from the estimated intercept, relative price, and weekend coefficients. | Converts model coefficients and a candidate alternative's features into a comparable preference score. |
| [`MDC_MODEL._mdc_data_transformation`](./itp_mrm_model.py#L1543) | Builds alternative-specific feature columns and two decision labels: the stayed-room alternative for upgrade logic and the booked-room alternative without upgrades. | Formats observations into the decisions and features required by the choice-model estimator. |
| [`MDC_MODEL._mdc_data_process`](./itp_mrm_model.py#L1580) | Derives the property's available room/bed alternatives, keeps baseline-eligible rows, fills missing shop prices from reservation rates where possible, flags/removes unmatched room-pool rows, applies upgrade-rate logic, and calls the transformation step. | Makes the training records internally consistent and prepares separate model inputs for retail-tied or non-retail bookings. |
| [`MDC_MODEL._mdc_nlogit`](./itp_mrm_model.py#L1656) | Builds the alternative-feature matrix and estimates alternative-specific coefficients by minimizing negative multinomial-logit log likelihood with SciPy. Applies coefficient bounds for baseline, price, weekend, benchmark-closure, and upgrade/no-upgrade features. | Quantifies how observed choices respond to room price and other modeled conditions, subject to business constraints on plausible coefficient directions/ranges. |
| [`MDC_MODEL._mdc_model_mask`](./itp_mrm_model.py#L1756) | Iterates through property/season groups, selects upgrade or no-upgrade decision/features, estimates coefficients for each group, and combines the estimates. | Allows preference patterns and price response to vary by property and season rather than forcing one coefficient set across all hotels. |
| [`MDC_MODEL._mdc_output_utility`](./itp_mrm_model.py#L1814) | Combines estimated parameters with historical bookings and average shop rates; calculates utility, exponentiated utility, historical booking share, and model-implied forecast share; formats and stores rate-comparison and parameter-estimate outputs. | Turns estimated coefficients into interpretable room-category shares and rate comparisons that can inform pricing decisions. |
| [`MDC_MODEL._mdc_model_run`](./itp_mrm_model.py#L1901) | Runs the grouped model twice: first with upgrade logic and then with no-upgrade logic, storing results under the current retail status. | Compares guest-choice estimates with and without room upgrades represented in the observed choices. |
| [`MDC_MODEL.prp_mdc_wupgrades`](./itp_mrm_model.py#L1930) | Runs preprocessing, model estimation, and output generation separately for retail-tied and non-retail observations. | Prevents retail and negotiated/non-retail booking behavior from being blended into one preference estimate. |
| [`run_cp_process`](./itp_mrm_model.py#L1958) | Constructs `MDC_MODEL`, invokes its retail/non-retail workflow, and returns average-rate/share outputs and parameter estimates for both groups. | Provides the public entry point for running the model once a suitable pandas input dataframe has been prepared. |

### Inner calculations in the estimator

Inside [`MDC_MODEL._mdc_nlogit`](./itp_mrm_model.py#L1656), two nested helpers do specific supporting work:

- **`log_likelihood(beta)`** calculates the utility and softmax choice probability for every alternative, then returns the negative log probability of the alternatives actually chosen. The optimizer minimizes this value to find coefficients that best explain observed choices.
- **`get_bounds(parameter_names, upgrade_flag, param_upgrad)`** assigns permitted coefficient ranges. In no-upgrade mode it can hold price coefficients to previously estimated upgrade-model values; in both modes it applies baseline and benchmark-closure constraints.

## Individual function data-flow diagrams

Each diagram below is separate and names the actual returned dataframe(s), return value, or model state assigned by the function. These are in-memory output names; the source file does not write these results to destination Snowflake tables. `DataFrame` means the return object's runtime type is not newly renamed by the function. The field lists are the principal fields relevant to the next processing step, not a complete schema.

### Logging and extraction

#### `log_time`

```mermaid
flowchart LR
    A[Input: func callable] --> B[Define wrapper]
    B --> C[Return: wrapper callable]
    C -. invoked later .-> D[wrapper calls func with args and kwargs]
    D --> E[Log elapsed time and result]
    E --> F[Return: result from func]
```

#### Nested `wrapper` in `log_time`

```mermaid
flowchart LR
    A[Inputs: args, kwargs] --> B[Record start time]
    B --> C[Call wrapped func]
    C --> D[Capture result and elapsed time]
    D --> E[Log function name, elapsed seconds, result]
    E --> F[Return: result]
```

#### `get_data`

```mermaid
flowchart LR
    A[Inputs: session, PROP_CODES, current_run_date, days_past, staging_table] --> B[Resolve property list and date window]
    B --> C[Read and validate Snowflake source tables]
    C --> D[Normalize reservation, shop, room, season, event and segment data]
    A --> E[Read JSON config from staging_table]
    D --> F[Return tuple]
    E --> F
    F --> G[df_prp_property]
    F --> H[df_mrdw_hist]
    F --> I[df_marsha_rates_temp_filter]
    F --> J[room_pool_collection_def]
    F --> K[df_mios_kor_data]
    F --> L[df_event]
    F --> M[df_omni_rp]
    F --> N[df_season_inds]
    F --> O[df_prp_retail_segment]
    F --> P[config_file.to_pandas()]
```

#### `get_dow_profile`

```mermaid
flowchart LR
    A[Input: df_prp_property] --> B[Select prop_code and dowprofile]
    B --> C[Return: selected DataFrame with PROP_CODE and DOWPROFILE]
```

#### `get_standard_room_pool`

```mermaid
flowchart LR
    A[Inputs: df_prp_property, room_pool_collection_def] --> B[Keep COLLECTION_BENCHMARK_FLAG = Yes]
    B --> C[Rank RPC ascending per PROP_CODE]
    C --> D[Take rank 1 and join to properties]
    D --> E[Return: std_rp with prop_code and stdrmp]
```

#### `cp_obtain_room_pool_premiums`

```mermaid
flowchart LR
    A[Inputs: df_collection_room_pool, df_prp_property, df_bedtype, df_marsha_rates_temp, mshop_non_prem_flag_val] --> B[Join bed type; find distinct collection/bed combinations]
    B --> C[Join standard room pool and test standard benchmark eligibility]
    C --> D[Keep eligible property/inventory rows also present in shop data]
    C --> E[Build FAIL_REASON for ineligible properties]
    D --> F[Return: df_prem_room_pools]
    E --> G[Return: df_fail_status]
```

#### `create_mrdw_res_hist`

```mermaid
flowchart LR
    A[Inputs: df_mrdw_hist, df_omni_rp] --> B[Normalize types and reservation column names]
    B --> C[Aggregate stay-night rows; derive ACTUAL, segment length and rate qualification]
    C --> D[Keep actual stays and identify contiguous segments]
    D --> E[Aggregate total rooms, revenue, true LOS, arrival date and DOW]
    E --> F[Return: df_mrdw_res]
```

#### `summarize_marsha_shops`

```mermaid
flowchart LR
    A[Inputs: df_season_inds_temp2, df_marsha_rates_temp, df_prem_room_pools, df_mios_kor_data, df_dow_profile, first_date, last_date, mshop_rate_arrdt_minus_days, prem_diff_lower_pctl, prem_diff_upper_pctl, session] --> B[Join shop rates to room-pool/bed setup]
    B --> C[Build arrival/booking-date template; add season and DOW context]
    C --> D[Derive standard/premium rates, closure flags and premium differentials]
    D --> E[Fill sparse rates; calculate percentile bounds and grouped averages]
    E --> F[Return tuple]
    F --> G[df_marsha_shop_rates]
    F --> H[df_marsha_shop_rates_agg]
    F --> I[df_season_ind_dates]
    F --> J[df_prem_diff_ratio_bounds]
    F --> K[df_rate_avail]
```

### Reservation filters and model-input preparation

#### `outlier_exclusion`

```mermaid
flowchart LR
    A[Inputs: df_mrdw_res, df_prp_retail_segment, df_dow_profile, df_prem_room_pools, df_season_ind_dates, df_prp_event_factor, outlier config] --> B[Keep valid actual bookings; add retail, DOW, event, season and room-pool context]
    B --> C[Calculate booking rate and weighted rate statistics]
    C --> D[Create RATE_LOW and RATE_HIGH by property/season/room/retail]
    D --> E[Filter bookings within bounds; derive NET_REV]
    E --> F[Return: df_mrdw_hist_filtered]
    D --> G[Return: df_all_res_rates_bounds]
```

#### `cp_output_discount_factors`

```mermaid
flowchart LR
    A[Inputs: df_mrdw_hist_filtered, df_marsha_shop_rates, mshop_non_prem_flag_val] --> B[Aggregate bookings and revenue by room/date/retail]
    B --> C[Join to shop benchmark; calculate RETAIL_REV]
    C --> D[Aggregate booking vs benchmark revenue]
    D --> E[Return: df_discount_factors with DISC_FACTOR]
    A --> F[Aggregate all and retail bookings by property/season/WE_IND]
    F --> G[Return: df_retail_tied_percent with RETAIL_TIED_PERCENT]
```

#### `mdc_data_preprocess`

```mermaid
flowchart LR
    A[Inputs: prop_list, retail_tied_yn, df_prem_room_pools, df_marsha_shop_rates, df_marsha_shop_rates_agg, df_season_ind_dates, df_mrdw_hist_filtered, baseline_rp, coefficient bounds] --> B[Check property collection counts against shop alternatives]
    B --> C[Pivot PRFVALS and per-alternative rate/difference/closure fields]
    C --> D[Filter reservation rows by retail_ind; join shop features]
    D --> E[Add NUM_RPC, MISMATCH_FLAG, BASELINE_BED_TYPE and bounds]
    E --> F[Return: df_preprocess]
```

### Choice-model preparation and estimation

#### `MDC_MODEL.__init__`

```mermaid
flowchart LR
    A[Input: df_mdc_preprocess pandas DataFrame] --> B[Separate model rows from average shop-rate fields]
    B --> C[Set mdc_input_data_pd]
    B --> D[Set df_marsha_shop_rates_agg]
    A --> E[Read prop_list and coefficient bounds; initialize result state]
    C --> F[No explicit return: initialized MDC_MODEL instance]
    D --> F
    E --> F
```

#### `MDC_MODEL._mdc_modify_rates`

```mermaid
flowchart LR
    A[Inputs: df, self.rpc_bed_comb] --> B[For matching bed types, map higher stayed premium to booked alternative rate]
    B --> C[Return: modified df]
```

#### `MDC_MODEL.utility_calc`

```mermaid
flowchart LR
    A[Inputs: df with alternative coefficients and price_ratio/weekend_ind] --> B[Calculate utility = intercept + price effect + weekend effect]
    B --> C[Return: df with utility populated]
```

#### `MDC_MODEL._mdc_data_transformation`

```mermaid
flowchart LR
    A[Input: df with alternative rate/closure fields and booked/stayed labels] --> B[Create price, prcrates, prcbocs, noupgrdprc and feature columns]
    B --> C[Create decision_wupg and decision_noupg]
    C --> D[Select model columns and assign row id]
    D --> E[Return: df2 with prop_code, season_ind, id, num_rpc, decision_wupg, decision_noupg and generated feature columns]
```

#### `MDC_MODEL._mdc_data_process`

```mermaid
flowchart LR
    A[Inputs: df, retail_tied_yn] --> B[Derive baseline_bed_flag and rpc_bed_comb]
    B --> C[Keep baseline-eligible rows; create alternative rate/difference fields]
    C --> D[Flag and remove unmatched booked/stayed alternatives]
    D --> E[Apply weekend and upgrade-rate logic via _mdc_modify_rates]
    E --> F[Set/filter self.prop_mrdw_hist_w_rate_flag]
    F --> G[Call _mdc_data_transformation]
    G --> H[Return: mdc_input_data with retail_ind]
```

#### `MDC_MODEL._mdc_nlogit`

```mermaid
flowchart LR
    A[Inputs: df, feature_name, alternatives, param_upgrad, upgrade_flag] --> B[Build X_reshaped and decision_indices]
    B --> C[log_likelihood computes negative chosen-choice log probability]
    A --> D[get_bounds creates parameter bounds]
    C --> E[SciPy minimize: L-BFGS-B]
    D --> E
    E --> F[Return: results_df; index beta feature/alternative, column Value]
```

#### Nested `log_likelihood` in `_mdc_nlogit`

```mermaid
flowchart LR
    A[Input: beta] --> B[Reshape beta by alternative and feature]
    B --> C[Calculate alternative utility and softmax probabilities]
    C --> D[Select probability of each observed decision]
    D --> E[Return: negative log-likelihood scalar]
```

#### Nested `get_bounds` in `_mdc_nlogit`

```mermaid
flowchart LR
    A[Inputs: parameter_names, upgrade_flag, param_upgrad] --> B[Apply baseline, price, weekend, closure and upgrade rules]
    B --> C[Return: bounds list for optimizer]
```

#### `MDC_MODEL._mdc_model_mask`

```mermaid
flowchart LR
    A[Inputs: input_data, upgrade_flag] --> B[Split input_data by prop_code and season_ind]
    B --> C[Choose upgrade or no-upgrade decision/features]
    C --> D[Call _mdc_nlogit for each property-season]
    D --> E[Append coefficient rows]
    E --> F[Return: parameter_estimates with prop_code and season_ind]
```

## Expanded output and orchestration data-flow diagrams

## 1. `MDC_MODEL._mdc_output_utility`

```mermaid
flowchart TD
    A[Current MDC_MODEL state] --> B[Filter prop_mrdw_hist_w_rate_flag where baseline premium room is open]
    B --> C[Group bookings by property, season, booked room category, bed type and weekend]
    C --> D[Check for seasons with no historical booking rows]
    D --> E[Replicate available historical booking groups for missing season IDs]
    E --> F[Rename booking and room-category fields; derive we_ind Y or N]
    F --> G[Inner join df_marsha_shop_rates_agg on property, season, weekend, premium flag and bed type]
    G --> H{retail_tied_yn}
    H -->|1| I[Read param_est_w_noupgrad_y]
    H -->|0| J[Read param_est_w_noupgrad_n]
    I --> K[Rename no-upgrade price coefficients to beta_price names]
    J --> K
    K --> L[Pivot coefficients by property and season]
    L --> M[Join coefficients to historical bookings and average shop rates]
    M --> N[Calculate price_ratio and initialize utility]
    N --> O[utility_calc: calculate alternative utility]
    O --> P[Calculate exp_utility]
    P --> Q[Aggregate sum_exp_utility and sum_all_bkngs by property, season and weekend]
    Q --> R[Calculate hist_perc and fcst_perc]
    R --> S[Find baseline room average premium benchmark rate]
    S --> T[Calculate Rate_PremRmCat and sort output]
    T --> U{retail_tied_yn}
    U -->|1| V[Store df_retail_tied_average_rates]
    U -->|0| W[Store df_non_retail_average_rates]
    K --> X[Reshape parameter estimates to long format]
    X --> Y[Derive premium_room_flag, bed_type_flag and parameter; sort]
    Y --> Z{retail_tied_yn}
    Z -->|1| AA[Store df_retail_tied_param_estimates]
    Z -->|0| AB[Store df_non_retail_param_estimates]
    V --> AC[Return None; results remain on model instance]
    W --> AC
    AA --> AC
    AB --> AC
```

## 2. `MDC_MODEL._mdc_model_run`

```mermaid
flowchart TD
    A[Input: mdc_input_data] --> B[Set upgrade_flag = 1]
    B --> C[Call _mdc_model_mask with upgrade logic]
    C --> D{retail_tied_yn}
    D -->|1| E[Store param_est_w_upgrades_y]
    D -->|0| F[Store param_est_w_upgrades_n]
    E --> G[Set upgrade_flag = 0]
    F --> G
    G --> H[Call _mdc_model_mask with no-upgrade logic]
    H --> I{retail_tied_yn}
    I -->|1| J[Store param_est_w_noupgrad_y]
    I -->|0| K[Store param_est_w_noupgrad_n]
    J --> L[Return None; estimates remain on model instance]
    K --> L
```

`_mdc_model_mask` performs the property/season grouping and calls `_mdc_nlogit`; this function stores the returned estimates in the appropriate attributes for the current retail segment.

## 3. `MDC_MODEL.prp_mdc_wupgrades`

```mermaid
flowchart TD
    A[Initialized MDC_MODEL instance with mdc_input_data_pd] --> B[Filter retail_ind = 1]
    B --> C[Call _mdc_data_process with retail_tied_yn = 1]
    C --> D[Retail model-ready dataframe: mdc_input_data_y]
    D --> E[Call _mdc_model_run]
    E --> F[Estimate with upgrade_flag = 1 and 0; store retail parameter attributes]
    F --> G[Call _mdc_output_utility]
    G --> H[Store retail average-rate/share output and retail parameter estimates]
    A --> I[Filter retail_ind = 0]
    I --> J[Call _mdc_data_process with retail_tied_yn = 0]
    J --> K[Non-retail model-ready dataframe: mdc_input_data_n]
    K --> L[Call _mdc_model_run]
    L --> M[Estimate with upgrade_flag = 1 and 0; store non-retail parameter attributes]
    M --> N[Call _mdc_output_utility]
    N --> O[Store non-retail average-rate/share output and non-retail parameter estimates]
    H --> P[Return None; outputs remain on model instance]
    O --> P
```

## 4. `run_cp_process`

```mermaid
flowchart TD
    A[Input: input_df pandas DataFrame] --> B[Instantiate model = MDC_MODEL(input_df)]
    B --> C[Call model.prp_mdc_wupgrades]
    C --> D[Retail and non-retail preprocessing, model estimation and output generation]
    D --> E[Read model.df_retail_tied_average_rates]
    D --> F[Read model.df_non_retail_average_rates]
    D --> G[Read model.df_retail_tied_param_estimates]
    D --> H[Read model.df_non_retail_param_estimates]
    E --> I[Return 4-item tuple]
    F --> I
    G --> I
    H --> I
    I --> J[1. Retail average rates and shares]
    I --> K[2. Non-retail average rates and shares]
    I --> L[3. Retail parameter estimates]
    I --> M[4. Non-retail parameter estimates]
```

## Output contract

`run_cp_process(input_df)` returns, in this exact order:

1. `df_retail_tied_average_rates`
2. `df_non_retail_average_rates`
3. `df_retail_tied_param_estimates`
4. `df_non_retail_param_estimates`

The four methods above store intermediate and final results as attributes on the `MDC_MODEL` instance. `_mdc_output_utility`, `_mdc_model_run`, and `prp_mdc_wupgrades` return `None`; the public `run_cp_process` function returns the four dataframes as a tuple.

## Business interpretation

The business question behind the model is: **when guests choose among a property's available room categories, how do relative prices and observed conditions relate to the room category they book?** The code builds evidence for that question in several steps:

1. **Define the room ladder.** Room-pool setup identifies the standard benchmark and the premium categories/bed types that can be compared fairly.
2. **Reconstruct the choice context.** Shop records provide observed standard and premium rates and indicate when categories were closed; reservation history supplies the booked/stayed category, booking timing, and realized revenue.
3. **Make comparisons meaningful.** Season, weekday/weekend, retail status, events, and rate-program information help distinguish different business conditions. Outlier bounds reduce the effect of suspicious booking rates.
4. **Estimate preference and price response.** The multinomial-logit stage estimates utility coefficients by property and season. Relative price and weekend conditions contribute to each alternative's utility, while closure indicators account for unavailable room alternatives.
5. **Translate estimates into usable metrics.** Exponentiated utility is normalized into a model-implied share and compared with historical booking share. Separate retail-tied/non-retail and upgrade/no-upgrade runs let business users examine those behavior differences rather than treating all bookings as identical.

These outputs are **model estimates, not guaranteed causal effects or automatic price recommendations**. Their quality depends on input completeness, correct room-pool/benchmark mapping, the caller's preparation/orchestration, and the assumptions and bounds used in the model. The source code also contains a hard-coded reservation arrival-date cutoff in `get_data` for test-data selection; callers should confirm that this is appropriate for their execution context.


# ITP MRM Model: Flow and Function Guide

This guide explains the features and business purpose of the functions in [`itp_mrm_model.py`](./itp_mrm_model.py). It is written for readers who want to understand both the data processing and the room-pricing decisions the model is intended to support.

## What the model does

At a high level, the code prepares reservation and shop-rate history, maps rooms into standard and premium room-pool/bed-type alternatives, removes unsuitable reservation observations, and estimates how observed bookings relate to relative room prices and other choice conditions. Its choice-model output includes average rate/share comparisons and parameter estimates, separated into retail-tied and non-retail segments.

The function names and inputs show two connected layers:

1. **Snowpark preparation and pricing-history features** — reads and shapes property, reservation, shop-rate, season, event, room-pool, and configuration data.
2. **Pandas/SciPy choice modeling** — converts prepared observations into alternatives, estimates multinomial-logit coefficients, and derives expected utilities and forecast booking shares.

The file does **not** contain one orchestration function that calls every preparation function in sequence. The diagram below is a conceptual data flow inferred from the functions' inputs and outputs. A caller or external workflow must connect the preparation steps and pass the resulting model-ready dataframe to `run_cp_process`.

## End-to-end conceptual flow

![ITP MRM data-preparation and choice-model flow](./itp_mrm_model_flow.svg)

**Reading the diagram:** The upstream functions produce reusable dataframes; the diagram groups them by the data they prepare rather than asserting a complete function-call sequence. `mdc_data_preprocess` produces a Snowpark dataframe, while `MDC_MODEL` expects a pandas dataframe with the columns used by its methods. The conversion and any orchestration between these stages are the responsibility of the calling workflow.

## Function-by-function guide

### Shared logging and exceptions

| Function or class | What it does | Why it is needed |
|---|---|---|
| [`log_time`](./itp_mrm_model.py#L42) | Decorator that times the wrapped function and logs its name, elapsed time, and returned value. | Helps operators see which preparation step is slow and inspect its output while tracing a run. |
| [`NoDataToProcess`](./itp_mrm_model.py#L53) | Exception type used when required property/configuration/reference inputs are absent. | Distinguishes missing prerequisites from later processing failures. |
| [`failedToProcess`](./itp_mrm_model.py#L56) | Exception type used for certain required source-data failures. | Signals that the run cannot proceed because a required dataset is unavailable. |

### Data extraction and pricing-history preparation

| Function | What it does | Business need |
|---|---|---|
| [`get_data`](./itp_mrm_model.py#L60) | Reads property setup, reservation history, shop rates, room-pool collection definitions, inventory details, events, rate qualification, seasons, retail-segment indicators, and JSON configuration from Snowflake/staging. Applies property/date filters, normalizes selected columns, and returns Snowpark dataframes plus configuration converted to pandas data. | Gathers the facts and business controls needed to compare what guests booked with what room rates were available. Raises exceptions when required data is missing. |
| [`get_dow_profile`](./itp_mrm_model.py#L272) | Selects each property's day-of-week profile. | Supports weekday/weekend classification because demand and rates may differ by day type. |
| [`get_standard_room_pool`](./itp_mrm_model.py#L278) | Selects the lowest-ordered room-pool collection marked as the benchmark for each property and returns it as the standard room pool. | Establishes the baseline room category against which premium room rates can be compared. |
| [`cp_obtain_room_pool_premiums`](./itp_mrm_model.py#L308) | Joins room-pool definitions to bed types and shop availability, identifies properties with a standard benchmark and multiple collection/bed-type combinations, and returns eligible premium-room-pool rows plus failure reasons for ineligible properties. | Defines the room alternatives whose premiums the model can evaluate, and prevents properties without a usable baseline/alternative setup from being modeled as if they were eligible. |
| [`create_mrdw_res_hist`](./itp_mrm_model.py#L440) | Normalizes reservation fields, consolidates stay-night rows, keeps actual (non-cancelled) stays, attaches rate-program qualification, and groups contiguous stay segments when dates, room pool, room count, or rate-program characteristics change. Returns consolidated reservation records with total revenue, length of stay, arrival date, room count, and day of week. | Converts operational reservation detail into comparable booking observations while preserving meaningful changes during a stay. |
| [`summarize_marsha_shops`](./itp_mrm_model.py#L696) | Aligns shop rates with room-pool/bed-type setup, seasons, booking dates, and day profiles. Derives standard and premium rates, closure flags, premium differentials, percentile bounds, imputed benchmark values, average shop-rate datasets, and room-pool rate availability. | Reconstructs the price/availability choices a guest could have seen, including a standard benchmark, to compare against actual bookings and handle sparse shop observations. |

### Reservation filtering and commercial metrics

| Function | What it does | Business need |
|---|---|---|
| [`outlier_exclusion`](./itp_mrm_model.py#L1077) | Removes invalid/cancelled or too-small reservation records; adds retail, event, season, and room-pool context; calculates booking rates; estimates booking-weighted rate bounds by property/season/room pool/retail status; and returns filtered records plus the bounds used. | Reduces the influence of invalid records and extreme rates so estimated guest price response is based on credible booking observations. |
| [`cp_output_discount_factors`](./itp_mrm_model.py#L1258) | Joins filtered bookings to premium benchmark shop rates. Calculates booking revenue relative to benchmark retail revenue as a discount factor, and calculates the fraction of bookings marked retail by property, season, and weekday/weekend. | Summarizes realized pricing versus benchmark and the retail/non-retail booking mix for commercial reporting or downstream pricing logic. |
| [`mdc_data_preprocess`](./itp_mrm_model.py#L1304) | Checks room-pool/bed-type combinations against shop data; pivots rates, differences, and closure flags into alternative-specific columns; filters reservations by the requested retail status; joins booking observations to shop features; and adds baseline bed type and coefficient bounds. Returns model-ready Snowpark data. | Creates a consistent choice-model training table in which each booking can be compared with the set of room alternatives and their observed prices/availability. |

### Choice model and outputs

| Function or method | What it does | Business need |
|---|---|---|
| [`MDC_MODEL.__init__`](./itp_mrm_model.py#L1481) | Stores the prepared pandas input, saves average shop rates by alternative, reads property and coefficient-bound values, and initializes model-result fields. | Establishes the model's working data and state for separate retail/non-retail model runs. |
| [`MDC_MODEL._mdc_modify_rates`](./itp_mrm_model.py#L1509) | Applies the configured upgrade logic to alternative price columns when the stayed room is a higher premium category than the booked category (for matching bed types). | Represents an upgrade in the choice alternatives so upgraded stays are treated consistently in the model's rate features. |
| [`MDC_MODEL.utility_calc`](./itp_mrm_model.py#L1530) | Calculates alternative utility from the estimated intercept, relative price, and weekend coefficients. | Converts model coefficients and a candidate alternative's features into a comparable preference score. |
| [`MDC_MODEL._mdc_data_transformation`](./itp_mrm_model.py#L1543) | Builds alternative-specific feature columns and two decision labels: the stayed-room alternative for upgrade logic and the booked-room alternative without upgrades. | Formats observations into the decisions and features required by the choice-model estimator. |
| [`MDC_MODEL._mdc_data_process`](./itp_mrm_model.py#L1580) | Derives the property's available room/bed alternatives, keeps baseline-eligible rows, fills missing shop prices from reservation rates where possible, flags/removes unmatched room-pool rows, applies upgrade-rate logic, and calls the transformation step. | Makes the training records internally consistent and prepares separate model inputs for retail-tied or non-retail bookings. |
| [`MDC_MODEL._mdc_nlogit`](./itp_mrm_model.py#L1656) | Builds the alternative-feature matrix and estimates alternative-specific coefficients by minimizing negative multinomial-logit log likelihood with SciPy. Applies coefficient bounds for baseline, price, weekend, benchmark-closure, and upgrade/no-upgrade features. | Quantifies how observed choices respond to room price and other modeled conditions, subject to business constraints on plausible coefficient directions/ranges. |
| [`MDC_MODEL._mdc_model_mask`](./itp_mrm_model.py#L1756) | Iterates through property/season groups, selects upgrade or no-upgrade decision/features, estimates coefficients for each group, and combines the estimates. | Allows preference patterns and price response to vary by property and season rather than forcing one coefficient set across all hotels. |
| [`MDC_MODEL._mdc_output_utility`](./itp_mrm_model.py#L1814) | Combines estimated parameters with historical bookings and average shop rates; calculates utility, exponentiated utility, historical booking share, and model-implied forecast share; formats and stores rate-comparison and parameter-estimate outputs. | Turns estimated coefficients into interpretable room-category shares and rate comparisons that can inform pricing decisions. |
| [`MDC_MODEL._mdc_model_run`](./itp_mrm_model.py#L1901) | Runs the grouped model twice: first with upgrade logic and then with no-upgrade logic, storing results under the current retail status. | Compares guest-choice estimates with and without room upgrades represented in the observed choices. |
| [`MDC_MODEL.prp_mdc_wupgrades`](./itp_mrm_model.py#L1930) | Runs preprocessing, model estimation, and output generation separately for retail-tied and non-retail observations. | Prevents retail and negotiated/non-retail booking behavior from being blended into one preference estimate. |
| [`run_cp_process`](./itp_mrm_model.py#L1958) | Constructs `MDC_MODEL`, invokes its retail/non-retail workflow, and returns average-rate/share outputs and parameter estimates for both groups. | Provides the public entry point for running the model once a suitable pandas input dataframe has been prepared. |

### Inner calculations in the estimator

Inside [`MDC_MODEL._mdc_nlogit`](./itp_mrm_model.py#L1656), two nested helpers do specific supporting work:

- **`log_likelihood(beta)`** calculates the utility and softmax choice probability for every alternative, then returns the negative log probability of the alternatives actually chosen. The optimizer minimizes this value to find coefficients that best explain observed choices.
- **`get_bounds(parameter_names, upgrade_flag, param_upgrad)`** assigns permitted coefficient ranges. In no-upgrade mode it can hold price coefficients to previously estimated upgrade-model values; in both modes it applies baseline and benchmark-closure constraints.

## Individual function data-flow diagrams

Each diagram below is separate and names the actual returned dataframe(s), return value, or model state assigned by the function. These are in-memory output names; the source file does not write these results to destination Snowflake tables. `DataFrame` means the return object's runtime type is not newly renamed by the function. The field lists are the principal fields relevant to the next processing step, not a complete schema.

### Logging and extraction

#### `log_time`

```mermaid
flowchart LR
    A[Input: func callable] --> B[Define wrapper]
    B --> C[Return: wrapper callable]
    C -. invoked later .-> D[wrapper calls func with args and kwargs]
    D --> E[Log elapsed time and result]
    E --> F[Return: result from func]
```

#### Nested `wrapper` in `log_time`

```mermaid
flowchart LR
    A[Inputs: args, kwargs] --> B[Record start time]
    B --> C[Call wrapped func]
    C --> D[Capture result and elapsed time]
    D --> E[Log function name, elapsed seconds, result]
    E --> F[Return: result]
```

#### `get_data`

```mermaid
flowchart LR
    A[Inputs: session, PROP_CODES, current_run_date, days_past, staging_table] --> B[Resolve property list and date window]
    B --> C[Read and validate Snowflake source tables]
    C --> D[Normalize reservation, shop, room, season, event and segment data]
    A --> E[Read JSON config from staging_table]
    D --> F[Return tuple]
    E --> F
    F --> G[df_prp_property]
    F --> H[df_mrdw_hist]
    F --> I[df_marsha_rates_temp_filter]
    F --> J[room_pool_collection_def]
    F --> K[df_mios_kor_data]
    F --> L[df_event]
    F --> M[df_omni_rp]
    F --> N[df_season_inds]
    F --> O[df_prp_retail_segment]
    F --> P[config_file.to_pandas()]
```

#### `get_dow_profile`

```mermaid
flowchart LR
    A[Input: df_prp_property] --> B[Select prop_code and dowprofile]
    B --> C[Return: selected DataFrame with PROP_CODE and DOWPROFILE]
```

#### `get_standard_room_pool`

```mermaid
flowchart LR
    A[Inputs: df_prp_property, room_pool_collection_def] --> B[Keep COLLECTION_BENCHMARK_FLAG = Yes]
    B --> C[Rank RPC ascending per PROP_CODE]
    C --> D[Take rank 1 and join to properties]
    D --> E[Return: std_rp with prop_code and stdrmp]
```

#### `cp_obtain_room_pool_premiums`

```mermaid
flowchart LR
    A[Inputs: df_collection_room_pool, df_prp_property, df_bedtype, df_marsha_rates_temp, mshop_non_prem_flag_val] --> B[Join bed type; find distinct collection/bed combinations]
    B --> C[Join standard room pool and test standard benchmark eligibility]
    C --> D[Keep eligible property/inventory rows also present in shop data]
    C --> E[Build FAIL_REASON for ineligible properties]
    D --> F[Return: df_prem_room_pools]
    E --> G[Return: df_fail_status]
```

#### `create_mrdw_res_hist`

```mermaid
flowchart LR
    A[Inputs: df_mrdw_hist, df_omni_rp] --> B[Normalize types and reservation column names]
    B --> C[Aggregate stay-night rows; derive ACTUAL, segment length and rate qualification]
    C --> D[Keep actual stays and identify contiguous segments]
    D --> E[Aggregate total rooms, revenue, true LOS, arrival date and DOW]
    E --> F[Return: df_mrdw_res]
```

#### `summarize_marsha_shops`

```mermaid
flowchart LR
    A[Inputs: df_season_inds_temp2, df_marsha_rates_temp, df_prem_room_pools, df_mios_kor_data, df_dow_profile, first_date, last_date, mshop_rate_arrdt_minus_days, prem_diff_lower_pctl, prem_diff_upper_pctl, session] --> B[Join shop rates to room-pool/bed setup]
    B --> C[Build arrival/booking-date template; add season and DOW context]
    C --> D[Derive standard/premium rates, closure flags and premium differentials]
    D --> E[Fill sparse rates; calculate percentile bounds and grouped averages]
    E --> F[Return tuple]
    F --> G[df_marsha_shop_rates]
    F --> H[df_marsha_shop_rates_agg]
    F --> I[df_season_ind_dates]
    F --> J[df_prem_diff_ratio_bounds]
    F --> K[df_rate_avail]
```

### Reservation filters and model-input preparation

#### `outlier_exclusion`

```mermaid
flowchart LR
    A[Inputs: df_mrdw_res, df_prp_retail_segment, df_dow_profile, df_prem_room_pools, df_season_ind_dates, df_prp_event_factor, outlier config] --> B[Keep valid actual bookings; add retail, DOW, event, season and room-pool context]
    B --> C[Calculate booking rate and weighted rate statistics]
    C --> D[Create RATE_LOW and RATE_HIGH by property/season/room/retail]
    D --> E[Filter bookings within bounds; derive NET_REV]
    E --> F[Return: df_mrdw_hist_filtered]
    D --> G[Return: df_all_res_rates_bounds]
```

#### `cp_output_discount_factors`

```mermaid
flowchart LR
    A[Inputs: df_mrdw_hist_filtered, df_marsha_shop_rates, mshop_non_prem_flag_val] --> B[Aggregate bookings and revenue by room/date/retail]
    B --> C[Join to shop benchmark; calculate RETAIL_REV]
    C --> D[Aggregate booking vs benchmark revenue]
    D --> E[Return: df_discount_factors with DISC_FACTOR]
    A --> F[Aggregate all and retail bookings by property/season/WE_IND]
    F --> G[Return: df_retail_tied_percent with RETAIL_TIED_PERCENT]
```

#### `mdc_data_preprocess`

```mermaid
flowchart LR
    A[Inputs: prop_list, retail_tied_yn, df_prem_room_pools, df_marsha_shop_rates, df_marsha_shop_rates_agg, df_season_ind_dates, df_mrdw_hist_filtered, baseline_rp, coefficient bounds] --> B[Check property collection counts against shop alternatives]
    B --> C[Pivot PRFVALS and per-alternative rate/difference/closure fields]
    C --> D[Filter reservation rows by retail_ind; join shop features]
    D --> E[Add NUM_RPC, MISMATCH_FLAG, BASELINE_BED_TYPE and bounds]
    E --> F[Return: df_preprocess]
```

### Choice-model preparation and estimation

#### `MDC_MODEL.__init__`

```mermaid
flowchart LR
    A[Input: df_mdc_preprocess pandas DataFrame] --> B[Separate model rows from average shop-rate fields]
    B --> C[Set mdc_input_data_pd]
    B --> D[Set df_marsha_shop_rates_agg]
    A --> E[Read prop_list and coefficient bounds; initialize result state]
    C --> F[No explicit return: initialized MDC_MODEL instance]
    D --> F
    E --> F
```

#### `MDC_MODEL._mdc_modify_rates`

```mermaid
flowchart LR
    A[Inputs: df, self.rpc_bed_comb] --> B[For matching bed types, map higher stayed premium to booked alternative rate]
    B --> C[Return: modified df]
```

#### `MDC_MODEL.utility_calc`

```mermaid
flowchart LR
    A[Inputs: df with alternative coefficients and price_ratio/weekend_ind] --> B[Calculate utility = intercept + price effect + weekend effect]
    B --> C[Return: df with utility populated]
```

#### `MDC_MODEL._mdc_data_transformation`

```mermaid
flowchart LR
    A[Input: df with alternative rate/closure fields and booked/stayed labels] --> B[Create price, prcrates, prcbocs, noupgrdprc and feature columns]
    B --> C[Create decision_wupg and decision_noupg]
    C --> D[Select model columns and assign row id]
    D --> E[Return: df2 with prop_code, season_ind, id, num_rpc, decision_wupg, decision_noupg and generated feature columns]
```

#### `MDC_MODEL._mdc_data_process`

```mermaid
flowchart LR
    A[Inputs: df, retail_tied_yn] --> B[Derive baseline_bed_flag and rpc_bed_comb]
    B --> C[Keep baseline-eligible rows; create alternative rate/difference fields]
    C --> D[Flag and remove unmatched booked/stayed alternatives]
    D --> E[Apply weekend and upgrade-rate logic via _mdc_modify_rates]
    E --> F[Set/filter self.prop_mrdw_hist_w_rate_flag]
    F --> G[Call _mdc_data_transformation]
    G --> H[Return: mdc_input_data with retail_ind]
```

#### `MDC_MODEL._mdc_nlogit`

```mermaid
flowchart LR
    A[Inputs: df, feature_name, alternatives, param_upgrad, upgrade_flag] --> B[Build X_reshaped and decision_indices]
    B --> C[log_likelihood computes negative chosen-choice log probability]
    A --> D[get_bounds creates parameter bounds]
    C --> E[SciPy minimize: L-BFGS-B]
    D --> E
    E --> F[Return: results_df; index beta feature/alternative, column Value]
```

#### Nested `log_likelihood` in `_mdc_nlogit`

```mermaid
flowchart LR
    A[Input: beta] --> B[Reshape beta by alternative and feature]
    B --> C[Calculate alternative utility and softmax probabilities]
    C --> D[Select probability of each observed decision]
    D --> E[Return: negative log-likelihood scalar]
```

#### Nested `get_bounds` in `_mdc_nlogit`

```mermaid
flowchart LR
    A[Inputs: parameter_names, upgrade_flag, param_upgrad] --> B[Apply baseline, price, weekend, closure and upgrade rules]
    B --> C[Return: bounds list for optimizer]
```

#### `MDC_MODEL._mdc_model_mask`

```mermaid
flowchart LR
    A[Inputs: input_data, upgrade_flag] --> B[Split input_data by prop_code and season_ind]
    B --> C[Choose upgrade or no-upgrade decision/features]
    C --> D[Call _mdc_nlogit for each property-season]
    D --> E[Append coefficient rows]
    E --> F[Return: parameter_estimates with prop_code and season_ind]
```

### Output generation and orchestration

#### `MDC_MODEL._mdc_output_utility`

```mermaid
flowchart LR
    A[Inputs: current MDC_MODEL state and fitted parameter attributes] --> B[Aggregate hist_bookings; join df_marsha_shop_rates_agg]
    B --> C[Calculate utility, exp_utility, hist_perc and fcst_perc]
    C --> D[Format parameter estimates]
    D --> E{self.retail_tied_yn}
    E -->|1| F[Set df_retail_tied_average_rates]
    E -->|1| G[Set df_retail_tied_param_estimates]
    E -->|0| H[Set df_non_retail_average_rates]
    E -->|0| I[Set df_non_retail_param_estimates]
    F --> J[Return: None; outputs stored on instance]
    G --> J
    H --> J
    I --> J
```

#### `MDC_MODEL._mdc_model_run`

```mermaid
flowchart LR
    A[Input: mdc_input_data] --> B[Call _mdc_model_mask with upgrade_flag = 1]
    B --> C{self.retail_tied_yn}
    C -->|1| D[Set param_est_w_upgrades_y]
    C -->|0| E[Set param_est_w_upgrades_n]
    A --> F[Call _mdc_model_mask with upgrade_flag = 0]
    F --> G{self.retail_tied_yn}
    G -->|1| H[Set param_est_w_noupgrad_y]
    G -->|0| I[Set param_est_w_noupgrad_n]
    D --> J[Return: None; estimates stored on instance]
    E --> J
    H --> J
    I --> J
```

#### `MDC_MODEL.prp_mdc_wupgrades`

```mermaid
flowchart LR
    A[Input: initialized MDC_MODEL instance] --> B[Filter mdc_input_data_pd to retail_ind = 1]
    B --> C[Set mdc_input_data_y via _mdc_data_process]
    C --> D[Run _mdc_model_run and _mdc_output_utility]
    A --> E[Filter mdc_input_data_pd to retail_ind = 0]
    E --> F[Set mdc_input_data_n via _mdc_data_process]
    F --> G[Run _mdc_model_run and _mdc_output_utility]
    D --> H[Return: None; outputs stored on instance]
    G --> H
    H --> I[df_retail_tied_average_rates and df_retail_tied_param_estimates]
    H --> J[df_non_retail_average_rates and df_non_retail_param_estimates]
```

#### `run_cp_process`

```mermaid
flowchart LR
    A[Input: input_df pandas DataFrame] --> B[Construct model = MDC_MODEL(input_df)]
    B --> C[Call model.prp_mdc_wupgrades()]
    C --> D[Read four result attributes]
    D --> E[Return tuple]
    E --> F[df_retail_tied_average_rates]
    E --> G[df_non_retail_average_rates]
    E --> H[df_retail_tied_param_estimates]
    E --> I[df_non_retail_param_estimates]
```

## Business interpretation

The business question behind the model is: **when guests choose among a property's available room categories, how do relative prices and observed conditions relate to the room category they book?** The code builds evidence for that question in several steps:

1. **Define the room ladder.** Room-pool setup identifies the standard benchmark and the premium categories/bed types that can be compared fairly.
2. **Reconstruct the choice context.** Shop records provide observed standard and premium rates and indicate when categories were closed; reservation history supplies the booked/stayed category, booking timing, and realized revenue.
3. **Make comparisons meaningful.** Season, weekday/weekend, retail status, events, and rate-program information help distinguish different business conditions. Outlier bounds reduce the effect of suspicious booking rates.
4. **Estimate preference and price response.** The multinomial-logit stage estimates utility coefficients by property and season. Relative price and weekend conditions contribute to each alternative's utility, while closure indicators account for unavailable room alternatives.
5. **Translate estimates into usable metrics.** Exponentiated utility is normalized into a model-implied share and compared with historical booking share. Separate retail-tied/non-retail and upgrade/no-upgrade runs let business users examine those behavior differences rather than treating all bookings as identical.

These outputs are **model estimates, not guaranteed causal effects or automatic price recommendations**. Their quality depends on input completeness, correct room-pool/benchmark mapping, the caller's preparation/orchestration, and the assumptions and bounds used in the model. The source code also contains a hard-coded reservation arrival-date cutoff in `get_data` for test-data selection; callers should confirm that this is appropriate for their execution context.


