**Bidirectional Encoder Representations from Transformers**

#### BERT Family 
[Source](https://www.deepset.ai/blog/the-definitive-guide-to-bertmodels)

**RoBERTa**: Improved version of BERT with dynamic MLM (Masked Language Modeling). <br />
**PolyglottalBERT**: Multilingual BERTs. <br />
**BioBERT**: Model retrained on a biomedical corpus. <br />
**SciBERT**: A model trained on over one million published articles. <br />
**BERTweet**: a RoBERT model trained on 850 million tweets. <br />
**FinBERT**: Model trained on financial domain. <br /><br />

**BERT model distillation:**
Current research in BERT is using large, performant models to direct the training of smaller and more efficient models. <br />
The smaller, distilled model learns to imitate most of the larger model's learning knowledge, which the smaller models would not have the bandwidth to acquire during their own training.

#### Inner working of BERT 
[Source](https://gmihaila.medium.com/%EF%B8%8F-bert-inner-workings-1c3054cd1591)

InputEmbedding = TokenEmbedding + SegmentEmbedding + PositionEmbedding <br /><br />
TokenEmbedding: WordPiece embeddings<br />
SegmentEmbedding: To distinguish sentence A from sentence B (used in Next Sentence Prediction)<br />
PositionEmbedding: To encode token position, since transformers have no recurrence.<br /><br />

#### Components
Layers: 12 <br />
Hidden size: 768 <br />
Self-attention heads: 12 <br />
Parameters: ~110 M <br />
Input length: Up to 512 tokens <br />

#### E