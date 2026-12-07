# Results

By cleaning and combining the three datasets from Silchester and Stanwick, it is now possible to ask new questions and answer old ones more efficiently. Several examples of cross-site queries and any outputs (CSV files and charts) are provideed below, as written by `notebooks/Archaeological_Cross-Site_Queries_Template.ipynb`.

## Example 1: Instantaneous Answers

**How many finds are recorded as pre-conquest and post-conquest at Silchester and Stanwick?**

Prior to data cleaning, answering this question for the Silchester alone would require date mapping finds across 108 csv files and tallying the results. A daunting task without the use of SQLlite. This could be accomplished in Excel, albeit slowly---you would have to merge the tables from all 108 csv files before doing so, and then determine and add the period mappings. With a simple SQL query, our cross-site database can produce these results in an instant. 

<pre> SELECT
    site,
    relative_to_conquest,
    COUNT(record_id) AS artifact_count
FROM finds
WHERE relative_to_conquest != 'undated' AND relative_to_conquest IS NOT NULL
GROUP BY site, relative_to_conquest
ORDER BY site, artifact_count DESC; </pre>  
    
The results show a higher distribution of post-conquest finds at both sites. 

<img width="440" height="232" alt="image" src="https://github.com/user-attachments/assets/f413c2b4-31c2-42b7-9934-f6415f0f47db" /> 

## Example 2: Simplifying Complex Queries

**What is the percent change in distribution of artifact types before and after conquest?**

Answering this question requires a complex, nested query. Grouping and combining each datasets tables, and then further grouping them in the final database simplified this query.

<pre>| WITH dated_finds AS (
    SELECT
        site,
        LOWER(TRIM(material)) AS standardized_material,
        CASE
            WHEN LOWER(TRIM(relative_to_conquest)) = 'pre-conquest'
                THEN 'pre'
            WHEN LOWER(TRIM(relative_to_conquest)) = 'post-conquest'
                 AND LOWER(TRIM(CAST(spans_conquest AS TEXT)))
                     IN ('0', '0.0', 'false')
                THEN 'post'
        END AS period
    FROM finds
    WHERE material IS NOT NULL
      AND LOWER(TRIM(material)) NOT IN ('', 'unknown', 'unrecorded')
),
period_totals AS (
    SELECT
        site,
        SUM(CASE WHEN period = 'pre' THEN 1 ELSE 0 END) AS pre_total,
        SUM(CASE WHEN period = 'post' THEN 1 ELSE 0 END) AS post_total
    FROM dated_finds
    WHERE period IS NOT NULL
    GROUP BY site
),
material_counts AS (
    SELECT
        site,
        standardized_material,
        SUM(CASE WHEN period = 'pre' THEN 1 ELSE 0 END) AS pre_records,
        SUM(CASE WHEN period = 'post' THEN 1 ELSE 0 END) AS post_records
    FROM dated_finds
    WHERE period IS NOT NULL
    GROUP BY site, standardized_material
)
SELECT
    m.site,
    m.standardized_material,
    m.pre_records,
    t.pre_total,
    ROUND(100.0 * m.pre_records / t.pre_total, 1) AS pre_pct,
    m.post_records,
    t.post_total,
    ROUND(100.0 * m.post_records / t.post_total, 1) AS post_pct,
    ROUND(100.0 * (
        1.0 * m.post_records / t.post_total
        - 1.0 * m.pre_records / t.pre_total
    ), 1) AS change_pp
FROM material_counts AS m
JOIN period_totals AS t ON m.site = t.site
WHERE t.pre_total > 0 AND t.post_total > 0
ORDER BY change_pp DESC, m.site, m.standardized_material
""")</pre>

The results show an increase in metal usage and an overal decrease in pottery usage at Silchester. Stanwick did not show a percent change because their only recorded finds were ceramic. 

 <img width="517" height="263" alt="image" src="https://github.com/user-attachments/assets/6f5bf49a-7068-4067-8f76-4736a28bc764" /> 

 ## Example 3: Visualizing Cross Site Queries

**How does the the composition of artifacts change before and after conquest?**

This was the central research question before we ever selected our datasets. Above, we've shown how our cleaning templates and the resultant cross-site database can provide instant results to complex questions and simplify SQL queries. An added benefit of our template and its code is the ability to easily and cleanly visualize these results using python. The provided template has several visualization libraries built in, and the built in Gemini features of colab can allow anyone to produce their own customized visualizations. 

<pre>import matplotlib.pyplot as plt
import pandas as pd

# Filter data for Silchester and sort by change percentage points
plot_df = (
    df_change_test[df_change_test["site"] == "Silchester"]
    .sort_values(by="change_percentage_points", ascending=True)
)

# Set colors: negative changes in gray, positive changes in blue
colors = ["#b0b0b0" if x < 0 else "#1f77b4" for x in plot_df["change_percentage_points"]]

# Draw horizontal bar chart for change percentage points
fig, ax = plt.subplots(figsize=(10, 7))
bars = ax.barh(
    plot_df["standardized_material"],
    plot_df["change_percentage_points"],
    color=colors
)

plt.title("Silchester: Change in Material Share (Percentage Points)", fontsize=14)
plt.xlabel("Change (% points)", fontsize=12)
plt.ylabel("Material", fontsize=12)
plt.axvline(0, color="gray", linestyle="--", linewidth=0.8)

# Add value labels next to the bars
ax.bar_label(bars, fmt="%.1f%%", padding=3, fontsize=9)

plt.tight_layout()
plt.show()</pre>

The resulting graph makes clear the staggering increase in metal artifacts and decrease in ceramic goods at Silchester. The use of Cu-Al, a Roman-era blend of copper, is likely due to the importation of new goods from the empire. 

<img width="517" height="342" alt="image" src="https://github.com/user-attachments/assets/79009718-a2a2-4d4b-9235-e877312db8ae" />

 
