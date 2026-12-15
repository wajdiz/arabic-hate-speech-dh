# Activities for graduate seminars

Full instructions for the five activities of Chapter 14, *Hate Speech Detection in Arabic: Concepts, Resources, and Practical Approaches for Digital Humanities*. The chapter lists each activity in one line; the details are here. Activities 2 and 3 use `Activities_2_3.ipynb` and the prepared sample in this repository.

## Activity 1: Close reading of annotation guidelines

Read the annotation description of Mubarak et al. (2021) or Mulki et al. (2019). Identify three categories of examples the guidelines handle well and three that are insufficiently addressed, then write a one-page memo proposing amendments.

## Activity 2: Manual annotation and agreement

Working in pairs, annotate the prepared sample independently as hate speech, offensive but not hateful, or neither, following the worked annotation example in the chapter. Calculate Cohen's kappa (the notebook checks your calculation):

κ = (pₒ − pₑ) / (1 − pₑ)

where pₒ is the observed proportion of agreement and pₑ the agreement expected by chance from each annotator's label distribution. Discuss the items on which you disagreed, then compare your labels with the L-HSAB reference labels, noting that L-HSAB distinguishes abusive language rather than "offensive but not hateful".

## Activity 3: Evaluating a classifier against human annotation

Run the notebook, which trains a character n-gram classifier on the remaining L-HSAB tweets and builds a confusion matrix comparing its predictions on the sample with your adjudicated labels (mapped as neither to normal, offensive to abusive). Before counting any disagreement as a model error, examine it and classify it as a model error, a human annotation error, a difference between label schemes, or a case the guidelines leave ambiguous. Write a short analysis of the patterns using the conceptual framework of the chapter.

## Activity 4: Cultural and linguistic mapping

Choose a specific form of Arabic hate speech, such as sectarian slurs on Twitter during the Syrian conflict or hostility toward migrant workers in Gulf Arabic social media, and create a map of the relevant vocabulary, rhetoric, and historical context, distinguishing neutral retrieval terms from slurs.

## Activity 5: Ethical reflection on annotation practice

Read AlEmadi and Zaghouani (2024), then design an annotation protocol for a hypothetical Arabic hate speech project that incorporates its recommendations for annotator support.

## Readings

AlEmadi, M. M., & Zaghouani, W. (2024). Emotional toll and coping strategies: Navigating the effects of annotating hate speech data. In *Proceedings of the Workshop on Legal and Ethical Issues in Human Language Technologies @ LREC-COLING 2024* (pp. 66–72). ELRA and ICCL.

Mubarak, H., Rashed, A., Darwish, K., Samih, Y., & Abdelali, A. (2021). Arabic offensive language on Twitter: Analysis and experiments. In *Proceedings of the Sixth Arabic Natural Language Processing Workshop* (pp. 126–135). Association for Computational Linguistics.

Mulki, H., Haddad, H., Bechikh Ali, C., & Alshabani, H. (2019). L-HSAB: A Levantine Twitter dataset for hate speech and abusive language. In *Proceedings of the Third Workshop on Abusive Language Online* (pp. 111–118). Association for Computational Linguistics. https://doi.org/10.18653/v1/W19-3512
