## Machine Learning

### What are the best interview questions to evaluate a machine learning researcher?

Peter Skomoroch, Sr. Data Scientist @ LinkedIn:

**Q: How would you approach the Netflix Prize?**

**Q: How would you generate related searches on Bing?**

**Q: How would you suggest followers on Twitter?**

>  I ask them to describe a "Rolls Royce" solution that you could implement in 3 months, then a version you could implement in 3 weeks, and another version you could implement if you only had 3 days.  This tells you how adaptable they are and if they can come up with pragmatic approaches.

> Most of the things we build need to scale, so I probe them about how their approach would work on large amounts of data. MapReduce-based solutions are nice to see when appropriate.

Josh Reich:

> I like to ask people if they have a favorite algorithm. If they don't, then they are probably not what you were looking for.

> If they do, ask them to explain how it works to you. Now, depending on your level of technical knowledge about the field, you can get into great depth from this starting point. But even if your knowledge is marginal, the ability to explain a complex algorithm is a great indication of both their communication skills and their understanding of the field.

> As for ML specifics, ask about what they've done in the past. What tools they use. Are they someone who patches stuff together using Weka, or do they hand roll their own? 

> If your position is in any way like most data jobs, ask them about data cleaning, scaling and all the other painful things that most ML folks have to deal with before they get to ML. Are they comfortable doing the cleaning themselves, or do they only have experience in getting data in a pretty format?

Delip Rao @ Twitter:

**Q: Implement logistic regression training for binary classification.**

> I use some of those open-ended questions (like design a recommender system) as a warmup or as phone interview questions just to make sure the candidate has a basic idea of posing real-world problems as one of the well known classification, clustering, ranking problems.

> For onsite interviews I often tend to focus on a narrow problem that they can implement well in that time and test how well someone has a grasp of the theory behind it. Often ML interview candidates at Twitter come with a few years of industry experience (great hands on but at the risk of being unaware of literature and forgetting fundamentals) or straight out of grad school (mostly good awareness of literature and basics but little implementation experience). To be a successful ML practitioner it is important to have combination of both skills.

**Q: How will you make one small change in your training code to add L2 regularization?**

**Q: When is L2 preferred over L1 and vice-versa?**

**Q: Why does L2 produce smooth non-sparse weights?**

**Q: showing (or at least hand-waving) the equivalence between MLE with L2 and MAP estimation with a gaussian prior on the weights.**

Yin Zhu, PhD Student in Data Mining:

> Machine learning is more focused on algorithm/modeling, and it is based heavily on probability and numerical optimization. So besides asking hand-waving questions, derivations of the simplest forms of the ML algorithms should be asked.

**Q: Explain PLSI and SVD models in details on a whiteboard.**

> If time allows, you can bring up a recent paper (clever but easy to read, e.g. a KKDCup report with light math), and ask the interviewee to read and review the method in it, from various aspects such as time complexity, implementation difficulty, possible improvements, etc.

> This style of interview is similar to that in interviewing programmers, where they require writing working code to solve data structure/algorithm problems. Obviously FB or MS employees don't solve simple problems in their work, but such problems test the core skills.