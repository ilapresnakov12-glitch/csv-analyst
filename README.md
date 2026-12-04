# csv-analyst

A conversational data analyst agent built with the Mistral Agents SDK and
deployed as a managed agent on Mistral Cloud.

Give it a link to a CSV file in your Google Drive and ask questions in plain
language. It retrieves the file through your Google Drive connector, loads it
with four fixed tools — load_csv, describe_columns, filter_rows,
groupby_aggregate — and answers with real numbers computed from your data.
There is no arbitrary code execution: the agent has no sandbox, its built-in
programmatic tools are disabled, and it can only call those four tools.

Conversations are durable sessions on Mistral Cloud: follow-up questions in
the same conversation reuse the loaded dataset and everything discussed before.
