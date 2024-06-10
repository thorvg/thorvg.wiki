As specified in the [CODEOWNER](https://github.com/thorvg/thorvg/blob/main/CODEOWNERS) file, we designate a main maintainer for each module and expect them to diligently perform their roles as official reviewers. Basically, **PRs that involve modifications to a specific module must be thoroughly reviewed and approved by the module's reviewer**, and the **PR can only be merged when at least one designated module reviewer and total two ThorVG official reviewers**, including the project leader, have approved it. If a PR is neglected without review or cannot receive the approval of two or more reviewers due to the absence of the responsible maintainer for the module, the project lead, will take appropriate measures. **If reviewers intend to review but are unable to proceed with the review in 2 weeks due to personal reasons, please leave a comment on the PR indicating such**, and project lead will delay the PR review process accordingly.

To enhance the team's code review efficiency, this shares the guidelines for ThorVG's code review policy and provide feedback on potential improvements.

Code reviews are highly encouraged in the ThorVG project. The primary goals of code reviews are as follows:

- To improve the ThorVG software and maintain its stability
- To provide guidance for contributors who may not be familiar with ThorVG's policies and code

We primarily rely on GITHUB's automated system to ensure efficient code reviews. When someone submits a PR:

- The responsible person for the modified files is automatically assigned
- CI automated tests are performed

### 1. We recommend not conducting reviews until the CI automated tests have passed. 

Rely on the system and save your review time. Even if you don't point them out, the system will highlight at least the minimal errors in the PR, and the PR submitter must address these issues first based on the feedback received.

### 2. If you are designated as a reviewer for a PR, please conduct the review based on your maintaining position. (refer to the [CODEOWNER](https://github.com/thorvg/thorvg/blob/main/CODEOWNERS))

Be aware of which areas (folders or files) you are responsible for, and actively perform code reviews when PR requests pertain to your assigned modules. Maintainers should collaboratively prioritize maintaining their domains and strive to improve functionality and performance.

To achieve these goals, it is essential not only to prevent errors through code reviews but also to consider feature extensions and maintainability in software design and clean code. Please ask about any ambiguous points you have and resolve all potential problems in advance as possible.

Remember that by making your modules' code easy for others to read, you facilitate contributions to ThorVG. If the code becomes increasingly complex and difficult to maintain, it will be eventually deter contributions, leading to the deprecation of the functionality.

### 3. Reviewing a PR when you are not designated as a reviewer or when the PR pertains to an area for which you are not a [CODEOWNER](https://github.com/thorvg/thorvg/blob/main/CODEOWNERS). 

ThorVG still highly encourages reviews in these cases. However, please consider the following two scenarios:

#### 3.1 If the person who submitted the PR is the maintainer of the module being modified:
The maintainer likely knows more and has considered more factors than you. Therefore, be cautious that your feedback does not hinder the maintainer's development activities. It is not advisable to interfere with or waste the maintainer's time with unnecessary back-and-forth under the guise of a review.

Thus, if you are unsure, it is recommended not to add feedback. Instead, quietly observe and learn from how the maintainer makes modifications. Of course, questioning to satisfy your curiosity is good, but be aware that feedbacks/questions are different. 

Nevertheless, maintainers are human and can occasionally make mistakes. It is crucial to prevent such mistakes from introducing issues into ThorVG. Therefore, cross-reviews among maintainers are meaningful. If you identify a clear logical error, you must point it out. These logical errors include obvious memory violations, performance degradation, program malfunctions, potential/visible bugs, and compatibility issues with specifications, ABI, or API breaks and software design conflicts between modules.

If you can suggest cleaner code, feel free to do so. Any improvements should visibly reduce code complexity, such as by removing duplicate or unnecessary code and conditions.

#### 3.2 If the person who submitted the PR is not the maintainer of the module but another module's maintainer in [CODEOWNER](https://github.com/thorvg/thorvg/blob/main/CODEOWNERS) or just an external contributor:
- If they are another module's maintainer, perform the review similarly to 3.1.
- If they are an external contributor, review according to the guidelines outlined in point 2.