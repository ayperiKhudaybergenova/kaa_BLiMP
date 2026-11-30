# kaa_BLiMP

1. Randomly shuffle the correct and incorrect sentences in every pair.
2. Ask the model to score both sentences for grammatical plausibility.
3. Choose the sentence with the higher score.
4. Compare its choice with the correct answer.
5. Save all predictions and explanations in results_kaa_gr.csv.
6. Calculate accuracy and save incorrect predictions separately.

# Latin vs. Cyrillic script comparison for Karakalpak.

1.Collect 50 Karakalpak sentences.
2.Convert each sentence into both Latin and Cyrillic scripts
Check that both versions have the same meaning.
Test mBERT and XLM-RoBERTa on both versions.
Compare their grammatical scores and accuracy.
