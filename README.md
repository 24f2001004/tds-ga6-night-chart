# Revenue chart extraction

`report.json` holds the exact whole-dollar daily revenue for every date on the chart.
The page embeds each value as a small PNG of digits; `extract.txt` decodes those images
by exact pixel-font matching and checks each value against its plotted height.
