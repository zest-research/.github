# Zest

Evals, data, and environments for how molecules taste, smell, and behave.

[![ZestBench](https://raw.githubusercontent.com/zest-research/.github/main/profile/zestbench_headline_chart.png)](https://github.com/zest-research/zestbench)

**[ZestBench](https://github.com/zest-research/zestbench)** tests whether AI models can predict when two molecules switch rank as experimental conditions change across food, fragrance, skin permeability, and human olfactory receptors. On 10 experimental problems, 10 models get **84%** of Condition 1 predictions right from prompts alone. A problem counts only when both conditions are right: paired accuracy is **13%** (**Prompt Only**), **11%** (**Python Only**), and **44%** (**Python + Lab Data**). ZestBench ships as standalone JSON and as 60 Harbor `0.30.0` tasks.
