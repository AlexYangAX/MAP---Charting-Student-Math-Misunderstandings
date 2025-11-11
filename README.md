# MAP---Charting-Student-Math-Misunderstandings
Develop an intelligent system that can automatically identify conceptual misunderstandings in students' math problem-solving explanations. Then automatically determine if the answer is correct and identify any misconceptions. The evaluation metric for the competition is Mean Average Precision at K（K=3）.

Algorithm Descriptions:
This solution adopts a multi-model ensemble strategy that integrates 10 different large language models (LLMs) to enhance prediction accuracy. The system strikes a good balance between accuracy and efficiency, especially by optimizing and fine-tuning model outputs through refined weight allocation, significantly improving misunderstanding recognition accuracy. The key technologies of this solution are as follows:

1.Model Diversity: 4 self-trained models and 6 public pre-trained models, covering various LLM architectures such as Qwen, DeepSeek, and Hunyuan.

2.Training Optimization:
a)Focal Loss: Solves the imbalance in the Misconception categories by adjusting the loss function to apply a weight to the minority class.
b)LoRA Efficient Fine-Tuning: Significantly reduces memory and computational resource requirements while improving training speed.

3.Prompt Engineering:
a)Progressive Optimization from Simple Text to Structured XML Inputs: Ensures each model can better understand the context of student answers and explanations.
b)Sophisticated Input Formatting: Designs refined input formats that meet the needs of different models, maximizing their comprehension.

4.Ensemble Learning:
a)Triple Scoring Mechanism: Combines basic probabilities, model consistency, and confidence to calculate a final score for each sample and make predictions.
b)Performance-Based Weight Allocation: Weights the outputs of different models based on their performance, further enhancing prediction accuracy.
This approach combines large-scale model fusion and advanced training techniques, achieving high efficiency while significantly boosting prediction accuracy. It provides a reusable technical framework for AI applications in education.
