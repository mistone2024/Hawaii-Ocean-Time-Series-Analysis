# AI use log

List every use of an AI tool for this project (ChatGPT, Copilot, Claude, etc.).
If you used none, write "None."

| Date | Tool | What I asked or used it for | What I kept, changed, or rejected |
|---|---|---|---|
|  Nov. 2 | ChatGPT - 6 | "What does KeyError mean when importing xarray | Means that I'm trying to access a file that doesn't exist: Suggests that my file path is incorrect, Python can't find the NetCDF file because it's looking in my notebook's folder, instead needs to look at the overall data folder. ** "data/" means looking inside the current folder, "../data/ means go up one folder, then enter the data folder |
| Nov. 12 | ChatGPT - 6| "How to format a condition statement with Booleans"| Merged filtering Boolean statements into one condition argument, using '&' to tell Python that is reads true across all 3 arguments |
| Nov. 16 | ChatGPT - 6| "Structuring an argument that formats how Python interprets its data type from a float into a date" Problem was that stating the new condtion "date_condition" created a Boolean Series instead of converting the actual date values | use df["mdate"], pd.to_datetime() |