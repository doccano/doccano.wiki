- **This is just a research wiki, not mean doccano will follow this convention.**
- **Right now there are two roles in annotation process with doccano: Administrator and Annotator**


# What roles do data annotations need in engineering management

In general, the data annotation section can have three roles.

A) Annotator: The annotator is responsible for marking the data.

B) Auditor: The auditor is responsible for reviewing the quality of the marked data.

C) Administrator: Manage personnel, issue tasks, and count wages.

This data can only be used by engineer colleagues after the data has been reviewed and approved by the auditors.

# The basic process of data annotation

As long as they are products/technologies that are related to "supervised learning", such as image recognition, face recognition, natural language understanding, etc., they all have a must-go process:

```
> image: data annotation > model training > model test > product evaluation
```

Continuously use the labeled data to train the model, and constantly adjust the model parameters to obtain a model with higher metrics score.

A) Task assignment: Assume that the data marked by the annotator is one task at a time, each task can be divided into records by the administrator, or the whole process can be made into a "grab-the-order-style" and distributed directly by the background.

B) Annotation program design: need to consider how to improve efficiency, such as shortcut key settings, annotation autosave, etc. are all beneficial to improve annotation efficiency.

C) Progress tracking: The program tracks the work of the Annotator and the auditor separately, and can eliminate the lazy person by means of the "specified deadline".

D) Quality tracking: By calculating the labeling accuracy rate and the audited pass rate, the quality of the annotator can be tracked, and the quality of the marking personnel can be improved by using the "worst elimination" system.

E) Data optimization: This part needs advice from engineer colleagues, according to the product (task) needs. For example, we have a product (task) to recognize the vehicle. But it seems the recognition for  Volkswagen series car is very low. After tracking of the engineer, it shows that this series car is very similar to another brand. Then, in order to achieve a certain goal (for example, to increase the accuracy by 5%), the following methods can be used: A) Supplementary data: supplement the data of the Volkswagen car series. And it should not only add the positive example ("XXX" should be identified as the Volkswagen car), but also the negative case ("XXX" should not be recognized as the Volkswagen car), which can increase the recognition. B) Optimize data: Modify labels that are wrongly labeled.

### Reference 
- Translate from [炼丹笔记五：数据标注](https://zhuanlan.zhihu.com/p/56443169)
- Crowdsourcing Semantic Label Propagation in Relation Classification