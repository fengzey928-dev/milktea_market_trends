# Milk Tea Market Trends in Australia: A Google Trends Analysis

## Background & Research Question

As a hospitality worker with experience across two milk tea stores in Melbourne from April 2025 to July 2026, I observed several recurring patterns in customer preferences and seasonal demand. This project draws on that first-hand industry exposure while applying data analysis techniques central to my academic background, with the aim of demonstrating how domain experience and analytical skill can be combined to generate practical business insight.

Within these stores, both locations introduced matcha-based product lines, which quickly gained popularity and frequently sold out. At the same time, a substantial share of customers continued to favour traditional offerings, such as jasmine milk tea or plain brewed tea. Slushy-based drinks saw a marked seasonal spike in demand during summer, though orders persisted even in cooler months. Additionally, given Milo's strong cultural presence in Australia, one store introduced a Milo-based series that received positive feedback, including from local children.

These observations raised a central question this project seeks to explore: which beverage categories reflect genuine, structural shifts in consumer interest, and which merely represent short-term noise driven by external events or promotional activity?

## Methodology

- **Data source**: 
Google Trends, accessed via the `pytrends` library
- **Keyword selection**: 
Google Trends allows keywords to be matched to specific topic categories, which capture conceptual search intent rather than literal string matches. For this project, keyword selection prioritised the "Drink" category where available, with "Tea" as a secondary option when no suitable "Drink" category existed.

Several candidate keywords were tested and excluded during the initial screening stage. As Matcha was the primary category of interest, related alternatives such as Hojicha were also tested but excluded due to insufficient data volume. Attention then turned to traditional milk tea variants: "Jasmine Tea," "Camellia Tea," and "Black Tea" lacked a corresponding "Drink" category, whereas "Bubble Tea" met both criteria (Drink category and sufficient data volume) and was retained as the benchmark for traditional milk tea. "Fruit Tea" was also tested but excluded due to insufficient data. "Slushy" was selected as the third keyword based on its distinct peak patterns and adequate data volume. For the fourth keyword, "Oat Milk," "Latte," and "Milo" were compared with consideration of local Australian culture. Although many milk tea stores have adopted "Latte" in product naming to convey a premium positioning, the term predominantly reflects coffee-related search behaviour in Australia and was therefore excluded. "Oat Milk" exhibited a trend similar to Milo but with weaker thematic relevance to the milk tea category, so "Milo" was selected as the final keyword.

As a result, four keywords were selected, each representing a distinct analytical role: Matcha as the emerging category under investigation; Bubble Tea as the traditional benchmark, combining classic milk tea and brewed tea; Slushy as an icy, refreshing category potentially influenced by seasonal or promotional factors; and Milo as a culturally embedded, locally established category.
- **Time range**: 
Five years (July 20th, 2021 – July 20th, 2026), selected to capture the complete lifecycle of emerging trends—from initial low-level interest through to peak and any subsequent decline. A shorter window (e.g., 3 years) was tested but found to truncate the early growth phase of Matcha, omitting key structural context.
- **Geographic scope**: 
Australia (national level). State- or city-level granularity was considered but not adopted, as data volume at these finer geographic levels was insufficient to support reliable analysis.
- **Query method**: 
Topic mid codes used where available, to capture conceptual search intent rather than literal string matches

## Key Findings

![Milk Tea Category Trends](milktea_trends_annotated.png)

This line chart demonstrates the search interest trend of different milk tea categories from July 2021 to July 2026. For matcha, the search interest starts at 7 and the trend remains relatively flat in the initial period. After 2024, the search interest begins to rise, reaching its peak of 51 on June 1st 2025. Although it decreases after the peak, it ends with 28 which is rising by 300% compared with the data in 2021. This trajectory suggests Matcha has transitioned from a niche interest to a structurally emerging category within the Australian beverage market.

For Bubble Tea, the search interest starts at 15 and ends with 19. The trend shows a slow decline except for a sudden peak of 61 on Jan 29th, 2023. This spike was driven by a Google Doodle celebrating bubble tea's global popularity, a one-off event unrelated to genuine shifts in consumer demand. As such, it does not affect the overall five-year trend. Excluding this anomaly, Bubble Tea—serving as the traditional category benchmark—shows a modest decline in search interest over the five-year period.

In comparison, Slushy exhibits three peaks in the fourth quarter of 2025. The search interest of Slushy normally vibrates around 2-13, but all of these three peaks are higher than 60. The highest peak reached 100 on December 21st 2025. All three peaks were traced to product launches and promotions for home slushy-making machines (Kmart Slushy Maker and Ninja SLUSHi), rather than beverage consumption itself. This suggests that although 'Slushy' was selected under the Drink category, the keyword's search volume is substantially driven by appliance purchases rather than in-store drink orders—indicating a possible shift toward home preparation over in-store consumption.

For Milo, the search trend is very flat. It starts at 6 in 2021, ends with 7 in 2026. Fluctuations occur continuously throughout the five years but the index rarely varies by more than 5. This stability positions Milo as a resilient, culturally embedded category largely insulated from the trends affecting the other three beverages.


## Limitations

- Some keywords (e.g., Slushy) exhibit search volume influenced by product/appliance sales rather than purely beverage consumption
- Google Trends reflects relative search interest (0-100), not absolute search volume or sales data
- Topic classification (Tea vs. Drink) is not perfectly consistent across all keywords due to Google's underlying taxonomy
- **Search data vs. real-world observation**: Drawing on my hospitality experience, online search data should be interpreted alongside real-world observations from physical stores, as the two do not always align. Specifically: (1) low search volume does not necessarily indicate low popularity—this can result from language barriers, such as customers being unable to spell "Guihua" (the Chinese pinyin for osmanthus) despite genuine interest; (2) observed trends can be shaped by store-level factors such as inventory availability, independent of actual consumer demand; and (3) customer demographics matter—stores near CBDs or university campuses experience demand fluctuations aligned with academic semesters, whereas suburban locations show more stable patterns.

## Conclusion

Across the four categories analysed, only Matcha demonstrates a genuine structural increase in consumer interest, reflecting a real shift in the Australian milk tea market. The apparent surges in Bubble Tea and Slushy were both attributable to external noise—a global marketing event and appliance sales, respectively—rather than shifts in beverage consumption itself. Milo, meanwhile, remains a stable, culturally resilient category unaffected by these fluctuations. This distinction between structural trends and short-term noise is a critical consideration for any data-driven analysis of consumer behaviour.

## Next Steps

Future iterations of this project could incorporate qualitative data from in-store observations or sales records to validate and enrich the patterns identified through search trend analysis.