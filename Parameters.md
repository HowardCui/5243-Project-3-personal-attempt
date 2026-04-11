# GA4 Event Parameters — Data Studio A/B Test (Version A)

## Shared Parameters (Included in Every Event)

All custom events automatically include the following three parameters:

| Parameter | Example Value | Description |
|---|---|---|
| `ab_group` | `"A"` | Identifies the experiment group the user belongs to. Fixed as `"A"` for Version A and `"B"` for Version B. |
| `user_id_custom` | `"u_k3x9mw2pq"` | A unique user identifier randomly generated on page load. Stored in `sessionStorage` — persists within the same browser session and resets when the browser is closed. |
| `entry_time` | `1712789423000` | Unix timestamp (milliseconds) recorded when the user first opens the page. Used to calculate time elapsed at each step. |

---

## Event Reference

### 1. `ab_session_start`

- **Trigger**: Fires once immediately after the page finishes loading
- **Additional Parameters**: None
- **Corresponding Metric**: Entry time
- **Notes**: Marks the beginning of one experiment session. Combined with `entry_time`, it allows reconstruction of when each user entered the app.

---

### 2. `ab_source_selected`

- **Trigger**: Fires when the user clicks a data source radio button
- **Additional Parameters**:

| Parameter | Possible Values | Description |
|---|---|---|
| `source_type` | `"sample"` / `"upload"` | The data source type selected by the user |

---

### 3. `ab_upload_clicked`

- **Trigger**: Fires when the user selects the "Upload file" radio button
- **Additional Parameters**: None
- **Corresponding Metric**: Upload clicked
- **Notes**: Records upload intent. Fires even if the user does not complete the upload, making it useful for calculating the upload intent-to-completion conversion rate.

---

### 4. `ab_upload_success`

- **Trigger**: Fires when a dataset or file is successfully loaded
- **Additional Parameters**:

| Parameter | Example Values | Description |
|---|---|---|
| `source_type` | `"sample"` / `"upload"` | The data source type that was successfully loaded |
| `dataset_name` | `"penguins"` / `"mydata.csv"` | The name of the sample dataset or the uploaded filename |

- **Corresponding Metric**: Upload success rate
- **Notes**: Upload success rate = users who triggered `ab_upload_success` / users who triggered `ab_upload_clicked`

---

### 5. `ab_upload_error`

- **Trigger**: Fires when data loading fails
- **Additional Parameters**: None
- **Notes**: Combined with `ab_upload_clicked`, this can be used to calculate the failure rate and help diagnose issues.

---

### 6. `ab_summary_viewed`

- **Trigger**: Fires when the Summary tab renders after data is successfully loaded
- **Additional Parameters**: None
- **Corresponding Metric**: Summary viewed
- **Notes**: A mid-funnel checkpoint sitting between "upload success" and "visualization created." Used to determine whether users actively reviewed the data overview, and to compare drop-off at this step between Version A and Version B.

---

### 7. `ab_visualization_created`

- **Trigger**: Fires when a chart is successfully rendered on the EDA page
- **Additional Parameters**:

| Parameter | Possible Values | Description |
|---|---|---|
| `plot_type` | `"scatter"` / `"hist"` / `"box"` / `"bar"` | The type of chart the user generated |
| `x_var` | e.g. `"bill_length_mm"` | The variable selected for the X axis |

- **Corresponding Metric**: Visualization generation rate
- **Notes**: Visualization generation rate = users who triggered `ab_visualization_created` / total users

---

### 8. `ab_task_completed`

- **Trigger**: Fires when the user reaches the EDA page and a chart has been successfully generated. Fires only once per session.
- **Additional Parameters**:

| Parameter | Example Value | Description |
|---|---|---|
| `time_to_completion_sec` | `"47"` | Time in seconds from page entry to task completion, calculated in the browser as `(Date.now() - entry_time) / 1000` |

- **Corresponding Metrics**: Task completion rate, Time to completion
- **Notes**: Task completion rate = users who triggered `ab_task_completed` / total users. `time_to_completion_sec` can be compared across groups to evaluate efficiency differences between Version A and Version B.

---

### 9. `ab_tab_click`

- **Trigger**: Fires when the user clicks any navigation tab
- **Additional Parameters**:

| Parameter | Possible Values | Description |
|---|---|---|
| `tab_name` | `"Data Upload"` / `"Exploratory Data Analysis"` | The name of the tab the user clicked |

- **Notes**: Useful for analyzing navigation patterns between pages and assessing how smoothly users move through the interface.

---

## User Behavior Funnel

```
ab_session_start
       ↓
ab_source_selected
       ↓
ab_upload_clicked
       ↓
ab_upload_success / ab_upload_error
       ↓
ab_summary_viewed
       ↓
ab_visualization_created
       ↓
ab_task_completed
```

