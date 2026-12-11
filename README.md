<!--
## Modeling the Impact of Pets on Household Happiness: An Economic Approach
-->

<p align="center">
  <img src="./images/logoimg.jpg" width="650" />
</p>

## Summary

This project develops a family of microeconomic models to analyze how households allocate time and financial resources across pet ownership and care. Building on economic theories of fertility, the six models treat households as rational, utility-maximizing agents subject to joint budget-time constraints that incorporate both monetary expenditures and the opportunity cost of caregiving time. Marginal cost-benefit conditions characterize optimal pet quantity, caregiving intensity, and household consumption. Comparative statics derive testable hypotheses about household choices, and their robustness is evaluated across alternative model formulations. Computational experiments calibrated to empirical U.S. datasets visualize the household utility landscape and quantify how key parameters shape pet ownership, care, and expenditures. The findings highlight the central role of caregiving time costs in household decisions and provide economic insights into recent pet ownership and expenditure trends. Ultimately, this work aims to support informed pet ownership decisions, encourage responsible resource allocation, and help address pet relinquishment.

<!--
This project studies a family of formal models that describe how households make choices about pet ownership. Based on microeconomic theories of fertility, the proposed models analyze pet ownership as a rational, utility-maximizing choice. Each model considers key parameters in pet ownership choices and defines an economic problem to optimize these parameters with respect to household utility (welfare). The models yield marginal cost-benefit trade-offs to find the utility equilibrium. Comparative statics characterize the relationships among relevant parameters and derive hypotheses about pet ownership patterns over time. Computational experiments illustrate the household utility landscape and clarify how key parameters shape pet ownership choices. This work aids current/prospective pet owners to explore quantitative economic reasoning about pet ownership, with the goal of reducing impulsive acquisition, supporting better-organized care routines, and addressing the on-going trend of pet relinquishment.
-->
<!--

This project studies a formal model that describes how households make choices about pet ownership. Based on microeconomic theories of fertility, the proposed model applies economic principles, such as utility optimization, budget and time constraints, opportunity cost, and diminishing marginal utility, to analyze pet ownership as a rational, utility-maximizing choice. The model considers key parameters in pet ownership such as preferences for pets, the number and welfare of pets, the price of pet-care goods, caregiving time and intensity, and household income.

, and defines an economic problem to optimize these parameters with respect to household utility (welfare).

 an optimization problem to maximize the household utility by having pets and conducts a marginal cost-benefit analysis to find the utility equilibrium. This work also carries out comparative statics analysis to examine the relationships among relevant parameters and derive hypotheses about pet ownership phenomena in the past and future.  

The proposed model serves as a ground for computational experiments with empirical data. Experimental results illustrate a utility landscape for average pet owners in the U.S. and reveal the combinations of parameter values at and around the utility equilibrium. The results also show how those parameters impact the household's choices about pet ownership and caregiving. 

This work is intended to aid the current and prospective pet owners to explore quantitative economic reasoning about pet ownership in the hope of reducing the chances of impulse pet acquisition, helping schedule pet care routines better, and reversing the on-going trend of pet relinquishment. 

-->

## Models

This project has been developing and updating multiple economic models.

- Model 1 (August to December 2025)
  - The initial baseline model. Deprecated now.
  - Presented at ASSET 2025 ([abstract](./docs/asset25.pdf), [slides](https://docs.google.com/presentation/d/1cOlcLBsBsgApXNbVKq0WlTzS9Rx7XnBVRSnLIWNbKtE/edit?usp=sharing), [video](https://www.instagram.com/p/DXZTi0ek5K5/)), AnimalHack 2025 ([slides](https://docs.google.com/presentation/d/1jVFw6v7WuYL-fCS8_CAo-duVvMBiGqPtpaCk-j4YjjI/edit?usp=sharing)), and 2025 Summer Science Fair of the Japanese Language School of Greater Boston.

- Model 2 (January 2026 - )
  - Revised baseline model. The utility function is inherited from Model 1 without modification. The budget constraint is revised to incorporate an additional pet-ownership expense. This is a fixed per-pet cost per period (or amortized per-period equivalent for one-time costs) that is independent from caregiving intensity. Examples include licensing, insurance premiums, adoption fee (amortized), breeder cost (amortized), spay/neuter, (amortized), initial vet exam and vaccinations (amortized), and microchipping (amortized).
  - [Model description](model2/model2.pdf)
  - Published and presented at ISEC 2026 ([short paper](./docs/isec26-poster-paper.pdf), [poster](./docs/isec26poster.pdf))

- Model 3 (March 2026 - )
  - Revised from Model 2. The budget and time constraints are inherited from Model 2 without modification. The utility function is modified so that caregiving time and caregiving intensity serve as distinct inputs to produce pet welfare. This model clearly distinguishes these two inputs. Caregiving time represents the total time devoted to pet-related activities, including routine care (e.g., feeding, cleaning, and grooming), physical activities (e.g., walking, playing, and exercise), and emotional and social interactions (e.g., petting, bonding, and sitting together). In contrast, caregiving intensity captures the quality and resource intensity of care per unit time, including food quality (e.g., premium/healthy v.s. basic food and high-quality v.s. minimal treats), training intensity (e.g., structured v.s. casual training and consistency/effort level), attention intensity (e.g., focused interaction v.s. distracted presence), health/grooming quality (e.g., high-quality v.s. basic grooming and preventive care such as supplements and weight management), and environmental quality (e.g., comfortable v.s. basic living space and safe/enriched v.s. basic space). The utility function adopts a Cobb-Douglas form to combine caregiving time and intensity in the production of pet welfare.
  - [Model description](model2/model3.pdf)
  - Published and presented at IYRC Summer 2026 ([paper](./docs/iyrc26summer.pdf), [slides](https://docs.google.com/presentation/d/1Pwp4ZavvD47l2GeJLJAsJVJYq8epDJDoNnAj0Zi1QPE/edit?usp=sharing), video)

- Model 4 (March 2026 -)
  - Revised from Model 3. The budget and time constraints are inherited from Model 2 without modification. The utility function is modified to control the trade-off between pet quantity and pet quality (welfare) by varying their relative importance. This allows the model to represent different types of households such as those that prefer fewer, highly-cared pets and others that prefer a greater number of pets with less-intensive care. 
  - [Model description](model2/model4.pdf)
  - Published and presented at IYRC Summer 2026 ([paper](./docs/iyrc26summer.pdf), [slides](https://docs.google.com/presentation/d/1Pwp4ZavvD47l2GeJLJAsJVJYq8epDJDoNnAj0Zi1QPE/edit?usp=sharing), video)

  <!--
  - Revised baseline model. The budget and time constraints are inherited from Model 2. The utility funtion is modified to add the term "1 +" in the logarithmic pet-companionship term. This ensures that the argument of the logarithm is strictly positive, so utility remains finite and well-defined (i.e., avoids the ln⁡(0) singularity) even when pet ownership is zero (n = 0) or pet welfare is very low (q ≈ 0). 
  -->

- Model 5 (March 2026 -)
  - Revised from Model 2. The budget and time constraints are inherited from Model 2 without modification. The utility function is modified to have two separate companionship terms about pet quantity and pet quality (welfare). In Model 2, pet quantity and quality are combined into a single term.
  - [Model description](model2/model5.pdf)
  - Published and presented at IYRC Summer 2026 ([paper](./docs/iyrc26summer.pdf), [slides](https://docs.google.com/presentation/d/1Pwp4ZavvD47l2GeJLJAsJVJYq8epDJDoNnAj0Zi1QPE/edit?usp=sharing), video)

- Model 6 (March 2026 -)
  - Revised from Model 5. The budget and time constraints are inherited from Model 2 without modification. The utility function is modified so that caregiving time and caregiving intensity serve as distinct inputs to produce pet welfare. This model clearly distinguishes these two inputs. The utility function adopts a Cobb-Douglas form to combine caregiving time and intensity in the production of pet welfare.
  - [Model description](model2/model6.pdf)
  - Published and presented at IYRC Summer 2026 ([paper](./docs/iyrc26summer.pdf), [slides](https://docs.google.com/presentation/d/1Pwp4ZavvD47l2GeJLJAsJVJYq8epDJDoNnAj0Zi1QPE/edit?usp=sharing), video)

- Model 7 (March 2026 -)
  - Revised from Model 2. The utility function is modified to have an additional choice variable, discretionary caregiving time, in addition to pet quantity, caregiving intensity, and standard of living (consumption). This model decomposes caregiving time into required baseline time and discretionary enrichment time. First, each pet requires a fixed amount of basic care time, which is exogenous and represents essential activities such as feeding, watering, cleaning, mandatory hygiene, and minimum walking/exercise. Second, the household chooses discretionary enrichment time, which reflects additional time investment beyond the required baseline, including premium feeding (e.g., healthy foods, supplements, and non-essential treats), frequent water supply, non-essential brushing, grooming, bathing, and aesthetic care, leisure (e.g., walking beyond minimum exercise, going to pet parks, exploring new environments, playdates with other pets, teaching tricks, providing mental stimulation with toys), and social and emotional activities (e.g., playing, petting, cuddling, talking to and engaging with pets, and sitting with pets while relaxing), and health monitoring (e.g., preventive vet visits and at-home weight monitoring). This model considers discretionary caregiving time in the utility function as a choice variable and required caregiving time in the time constraint as an exogenous parameter. 
  - [Model description](model2/model7.pdf)
  - Published and presented at IYRC Summer 2026 ([paper](./docs/iyrc26summer.pdf), [slides](https://docs.google.com/presentation/d/1Pwp4ZavvD47l2GeJLJAsJVJYq8epDJDoNnAj0Zi1QPE/edit?usp=sharing), video)

## Awards
  - Best Social Science and Humanities Presentation Award, "The Economics of Pet Ownership: A Quantitative Analysis," *13th International Young Researchers' Conference (IYRC)*, July 2026. [announcement page](https://past.the-iyrc.org/iyrcsummer-2026.html)

## Publications
  - Hanna Suzuki, "The Economics of Pet Ownership: A Quantitative Analysis," **Best Social Science and Humanities Presentation Award**, In *Proc. of 13th International Young Researchers' Conference (IYRC)*, oral presentation paper, July 2026. [publisher page](https://past.the-iyrc.org/iyrcsummer-2026.html), [preprint](./docs/iyrc26summer.pdf), [presentation slides](https://docs.google.com/presentation/d/1Pwp4ZavvD47l2GeJLJAsJVJYq8epDJDoNnAj0Zi1QPE/edit?usp=sharing), [video](https://www.youtube.com/watch?v=GgZDT_cd234)
  - Hanna Suzuki, "Analyzing the Impacts of Pets on Household Wellbeing," In *Proc. of the 16th IEEE Integrated STEM Education Conference (ISEC)*, short paper, Princeton, NJ, March 2026. [publisher page](https://ieeexplore.ieee.org/xpl/conhome/1801287/all-proceedings), [preprint](./docs/isec26-poster-paper.pdf), [poster](./docs/isec26poster.pdf)
  - Hanna Suzuki, "Modeling and Visualizing the Impacts of Pets on Household Wellbeing," In *Proc. of 5th American Society of Science, Engineering and Technology Conference (ASSET)*, oral presentation abstract, December 2025. [preprint](./docs/asset25.pdf), [presentation slides](https://docs.google.com/presentation/d/1cOlcLBsBsgApXNbVKq0WlTzS9Rx7XnBVRSnLIWNbKtE/edit?usp=sharing), [video](https://www.instagram.com/p/DXZTi0ek5K5/)


## Presentations
  - Presented at a summer science fair of the Japanese Language School of Greater Boston ([poster](./docs/poster-jls.jpg) in Japanese) and won an award of excellence, September 2025.
  - Presented at [AnimalHack 2025](https://animalhack2025.devpost.com/) and won a [Grand Prix (1st Place) award](https://animalhack2025.devpost.com/project-gallery), September 2025. [presentation slides](https://docs.google.com/presentation/d/1jVFw6v7WuYL-fCS8_CAo-duVvMBiGqPtpaCk-j4YjjI/edit?usp=sharing)

## Informal Context to this Project

I wanted a pet, but my parents always disagreed, saying no one in our family has enough time to care for a pet. I went through stats, reports, and research papers about the time required for pet care, the benefits to having pets, pet relinquishment case studies at shelters, etc. Then I came across the economic theories for household fertility, which model the benefit and cost of children. I found them intriguing and thought they could be applied to model the benefit and cost of pets. This led me to studying those theories and expanding  my knowledge about microeconomics and calculus. I also tried to use my quantitative economic reasoning to convince my parents (which worked! I am looking for a cat now).

