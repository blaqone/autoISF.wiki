# autoIFS 3.0 Quick User Guide

### DISCLAMER 
> I am not a medically trained professional, and the methods I present here are derived solely from trial and numerical experimentation. For instance, I did not utilize a mathematical model to assess the reaction kinetics of free fatty acids, a factor contributing to temporary insulin resistance. Should you choose to experiment with these methods on your own, please be aware that you do so at your own risk and assume full liability for any consequences.


### PREFACE

This document serves to delineate the features of autoISF along with their corresponding settings. Specific tuning guidance is provided in the "How-to-..." guides currently in development or planning stages. These tuning recommendations are individualized and contingent upon your intended usage scenario for autoISF, such as testing, fine-tuning AAPS, adhering to a low-carb diet, engaging in extensive endurance exercise, or implementing a full loop with no carb announcements and manually triggered boluses.

In consolidating previous Quick Guides from earlier autoISF versions, this comprehensive document also introduces the latest features. Noteworthy enhancements in comparison to version 2.2.8.2 include:

* Internal handling of the IOB threshold method, minimizing overshoots, and automatically adapting to sensitivity changes, especially during exercise mode.
* Incorporation of specific automations featuring actions and triggers tailored to autoISF.
* Introduction of an activity monitor utilizing step counting as a more subdued form of exercise mode.

In version 2.2.8.2, a potential deficiency was identified in situations where glucose levels were decreasing, and glucose acceleration was already positive. This circumstance allowed for the extrapolation of a minimum glucose level, which, if projected to be below the target and expected within 15 minutes, warranted caution against strengthening the Insulin Sensitivity Factor (ISF). Consequently, the parameter bgBrake_ISF_weight is now employed instead of bgAccel_ISF_weight in such instances. It is essential to note that these situations were infrequent and, upon closer examination, less critical than initially anticipated. This is attributed to the fact that, in most cases, predictions fell below their threshold, leading to the disabling of SMB (Super Micro Boli) functionalities.
