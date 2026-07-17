# Lab-6-Association-Rule-Mining-with-Apriori-and-FP-Growth
# Association Rule Mining Using Apriori and FP-Growth

**Student Name:** Uzer Mohammed
**Course:** Advanced Big Data and Data Mining
**Dataset:** UCI Online Retail Dataset

## Purpose of the Lab

The purpose of this lab was to apply association rule mining techniques to a real-world transactional dataset. The UCI Online Retail dataset was cleaned, explored, and transformed into a transaction-item matrix suitable for market basket analysis. The Apriori and FP-Growth algorithms were used to identify frequent product combinations, while association rules were generated using support, confidence, and lift. Seaborn visualizations were also created to examine popular products, item co-occurrence, frequent itemsets, association-rule strength, and algorithm runtime.

## Key Insights

The original dataset contained 541,909 records. After removing cancelled transactions, negative quantities, invalid prices, missing product descriptions, duplicates, and administrative entries, 522,571 records remained. The France subset was selected for association mining and contained 382 invoices and 1,013 retained products.

Both Apriori and FP-Growth identified 471 frequent itemsets using a minimum support threshold of 3%. The results included 170 one-item sets, 231 two-item sets, and 70 three-item sets. Rabbit Night Light was the most frequent product in the France subset, with support of 19.37%. Other highly frequent products included Red Toadstool LED Night Light, Plasters in Tin Woodland Animals, and Plasters in Tin Circus Parade.

Both algorithms generated 253 association rules using a minimum confidence threshold of 60% and lift greater than 1. One of the strongest rules showed that customers purchasing the Spaceboy Childrens Cup also purchased the Dolly Girl Childrens Cup with 92.31% confidence and a lift of 22.04. Another rule showed that customers purchasing the Dolly Girl Childrens Cup and Spaceboy Childrens Bowl also purchased the Dolly Girl Childrens Bowl with 100% confidence and a lift of 21.22. These results suggest opportunities for product recommendations, coordinated bundles, cross-selling, and targeted promotions.

Apriori and FP-Growth produced identical frequent itemsets and association rules. However, Apriori was faster for this dataset, with a median runtime of 0.0446 seconds compared with 0.4053 seconds for FP-Growth. Apriori was approximately 9.09 times faster because the selected transaction matrix was relatively small and sparse, and the maximum itemset length was limited to three.

## Challenges and Decisions

One challenge was the presence of cancelled invoices, returned products, invalid prices, missing descriptions, and administrative records. These records were removed to ensure that only completed product purchases were included in the analysis. Product descriptions were also standardized by converting them to uppercase and removing extra spaces.

Another challenge was the high dimensionality of the full dataset, which contained thousands of products. To reduce memory usage and processing time, transactions from France were selected, and products appearing in fewer than two invoices were removed. A minimum support threshold of 3% and confidence threshold of 60% were chosen to balance meaningful pattern discovery, interpretability, and computational performance.

To ensure a fair comparison, both Apriori and FP-Growth were applied to the same Boolean transaction matrix using identical parameters. Each algorithm was executed three times, and the median runtime was reported to reduce the effect of temporary system activity.

## Conclusion

The lab demonstrated how association rule mining can uncover meaningful purchasing relationships in retail transaction data. Apriori and FP-Growth generated consistent results, while the association rules identified products that customers frequently purchased together. These insights can support product recommendations, promotional bundles, inventory planning, store layout, and cross-selling strategies.
