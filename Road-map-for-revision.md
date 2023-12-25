


# Recommendation by the Subject Editor (Dr. Dominique Gravel):

> The proposition of meta co-occurrence networks is appealing at first, but the interpretation gets rapidly confusing with the reading of the manuscript. I do agree with one of the reviewers that the hypotheses are vague and somehow disconnected from the analyses. Work could be done on them to bridge that gap, but it think the problem is deeper : the concept of meta co-occurrence networks is not developed enough. First of all, I would not call a farm-level co-occurrence network "local", each cow having its own local community the network is then already a meta-community. Second, while the links between microbes in networks are interpreted as shared abiotic and biotic selection pressure, the links between farms are much more elusive. Further, the weights within and between farms are introducing another level of complexity making the interpretation difficult. While the multilayer network is an intriguing object to study per se, its interpretation is very difficult and it's very unclear what it brings to the reader at the end. Both reviewers were nonetheless very constructive with complementary suggestions. Among them, I would give attention to the suggestion to test directly transitivity with joint probabilities and the possible issue with the sequence of entries in the construction of networks. Using counts instead of presence/absence may be overwhelming, but at least I would like the authors to give it some thoughts. Ecography does not offer the option of reject and resubmit. Which means that, even thought the decision is Major revision, I expect significant changes to the manuscript. As I said the idea of meta co-occurrence is very promising and therefore the authors should take time to make sure they establish the concept properly and make it accessible.  

Thank you for the decision. The reviewers have presented good arguments. While reviewer 1 is mostly concerned with...

# Reviewer: 1

> The authors build and analyze a multilayer co-occurrence network based on rumen microbiome data from 1012 cows in seven European farms. In the multilayer network, nodes represent microbes and layers represent farms. They study the transitive structure (presence of triangles) of individual farm layers and modularity patterns in the whole multilayer network.

> The general idea of using multilayer co-occurrence networks as a single mathematical object to compare the relative influence of local (biotic) and non-local (abiotic and non-microbe) processes on network structure and system function is interesting. However, I found the manuscript difficult to follow. I think the biggest issue is that the network analyses aren't very well motivated by the authors' hypotheses (which, moreover, are quite vague). I'm left wondering if the network analysis is even necessary; it feels like the authors had some network methods they wanted to implement, then came up with some hypotheses in an attempt to justify the analysis. I don't doubt that the network analysis is accurate, just that the point of  the analysis (besides studying the structure of a particular multilayer network) is unclear.

Some response...

> Another issue that doesn't help with the coherence of the manuscript is that the introduction sets up an *expectation* for what the to-be-analyzed multilayer network represents that is different from what it *actually* represents. One important example is the distinction between "local" and "non-local." The introduction suggests that "local" describes intra-layer processes and structure, such as direct biotic interactions, while "non-local" describes inter-layer processes and structure, such as species dispersal between layers. However, interlayer links in the rumen multilayer network are much more abstract, and the relevant local and non-local processes that might inform rumen multilayer network structure are not really introduced or discussed; the reader is left with an ill-defined dichotomy of "local" versus "non-local" that somehow encompasses both process and structure but is never completely explained in the case of rumen networks.

Tighten definitions and respond

> The initial use of "co-occurrence" is also confusing. This is because rather than the conventional interpretation (two things occurring at the same place at the same time) the authors really mean an increased *chance*, compared to general system prevalence, of seeing two microbial ASVs occurring together. Consider their explanation of transitivity, L84: "At the local scale, we hypothesized that there would be repeatable signatures of co-occurrence across farms because the function of the rumen microbiome was consistent regardless of location. Specifically, we tested for a non-random transitive signature such that if microbe A co-occurred with B, and B with C, then microbe A would also co-occur with C. Transitivity is a local measure of network clustering. Non-random transitivity would indicate that local co-occurrence structure was driven by either similar environmental conditions (A, B, and C occupy the same niche) or that there was a signature of interaction dependence." As most people would understand it, if A and B co-occurred, and B and C also co-occurred, then A and C *necessarily* co-occurred. What they really mean is that if A and B tend to occur together and B and C tend to occur together, then one would also expect A and C to occur together. Their use of "co-occurrence" becomes clearer as one moves through the text, but only after much confusion and struggle on the part of the reader (well, at least me).
> 

All this comment is just semantics. We do mean chance of co-occurrence.
- We rephrased the hypothesis using the exact phrasing suggested by the reviewer.

> This then leads to my first concern about a proposed hypothesis and the need for network analysis. If the authors are interested in testing whether there are conditional dependencies in microbe co-occurrence, then why not just test that directly. If the underlying hypothesis at the local scale is that the presence of some microbes increases the probability that some other microbes will be present, then why not just compute those conditional dependencies from the empirical data. In other words, instead of looking for cyclic closure (closing of triangles) among A, B, and C, why not see if prob(A and B and C) > prob(A) x prob(B) x prob(C). That would avoid having to perform the thresholding involved in building the co-occurrence network (L135). It would also avoid having to perform additional analysis (clustering coefficient) on a derived quantity (co-occurrence network), a derived quantity that also arbitrarily excludes some data (L162) and, moreover, requires the further step of network shuffling (L190) on that derived quantity (co-occurence network) that was itself generated by invoking a similar randomization procedure (L137). I'm not suggesting these analyses might not be valuable, but I don't feel they are currently justified well enough.

Respond after doing the analysis [[#^452fff]]. Also explain why transitivity is different than that analysis.

> As for the analyses at the non-local scale, I don't follow how the authors' hypothesis motivates the study of modularity in the multilayer network. Their hypothesis reads, L95: "If microbes tend to conserve their interaction partners more than expected by chance, then co-occurrence is not a local feature but rather repeatable at higher scales." I'm not sure this interpretation is consistent with the proposed test. Co-occurrence can be a local feature---for example, one never sees A without B---exactly because there is conservation of interaction patterns---for example, A needs the metabolites produced by B to survive. In any case, I'm not sure I follow the logic that goes from expectations regarding the similarity of co-occurrence partners across farms to studying the modularity of a multilayer network.

Mechanisms that underly co-occurrence are by definition local. For example, metabolite sharing is performed on very small spatial scales. However, these mechanisms may or may not be repeatable across patches. Therefore, while the mechanism operates at a local scale, the *pattern* may or may not be global. So: if one sees A with B in one place but not in another, that means that their co-occurrence is place-specific. On the other hand if one always sees A with B, then their *pattern* of co-occurrence is non-local, which means that the mechanisms that underly their interaction are repeatable.

> Then the whole construction of the multilayer network (L210), five pages later, is confusing. The purpose and interpretation of intralayer link weights is not clear---all of a sudden the identity of individual cows seems to matter, after suggesting they don't earlier in the text (Fig. 1 caption: "co-occurrence calculation creates a microbial co-occurrence network without cows"). Then, L223: "The interlayer link definition encodes the extent to which local vs global processes affect local co-occurrence and maps local co-occurrence patterns to the meta-community level. If the node has identical co-occurrence partners, the interlayer link is 1, giving high weight to global processes..." but I have no idea what sort of "local vs global processes" we're talking about and how they relate to "local co-occurrence patterns" and how we're mapping "local co-occurrence patterns" to "the meta-community level."

Reinforce the definition of interlayer links and the discussion on non-local processes.

> Anyway, I'm curious to read comments by other reviewers. Perhaps it's just me that hasn't been able to relate the motivating hypotheses for the study (I'm still not 100% sure what they are) to the network analysis (which itself seems technically sound). Basically, I'm not sure I understand the purpose of the study, besides applying some network methods to a particular data set. Hopefully the authors can clarify the motivation and framing of the network analyses, which would help with coherence and appreciating to what extent the proposed approach is informative and generalizable.

Explain that the purpose is clearly stated in the introduction. Reiterate the hypotheses more clearly Explain why network analyses.

# Reviewer: 2

In this work, the authors set out to apply ideas and approaches from the field of “network ecology” to 16S rRNA gene sequencing data in order to try to understand the contribution of local vs. regional processes in structuring the rumen microbiome in multiple farms across several different countries. To do so, the authors built a multilayered network in which microbes are connected within and between farms, forming a meta-co-occurrence network. Overall, I like the creative approach which the authors should be applauded on. There are some weaknesses which, I think, may be due to an unfamiliarity of analyzing this type of data. However, as my goal is trying to assist the authors in improving the analysis, I will not focus on these per se.   

## Larger thoughts

>For the co-occurrence networks computed for each farm, I think it is good to use a somewhat less stringent threshold (e.g., 30% as the authors use). However, I would recommend to use a stricter threshold for the multilayer network. As the authors point out on line 287, the reason why P^U_i is low, is because of the high number of ASVs. I would therefore only compute partner fidelity for the most prevalent ASVs in each farm. Thus, I would only draw a link between ASV i in farm A and B (i.e., to itself) if it is present in say 80% of the cows in farm A and 80% of the cows in farm B (alternatively, e.g., 80% of the cows in farm A+B). This would correspond to a stringent core microbiome defined across farms.
> 
It is somewhat unclear how the authors do this now; links between farms can only be drawn if the same ASV is present in at least two farms - which Fig. 2 indicates is 70% of the ASVs. For the partners’ of ASV i per farm, I would still use the less stringent threshold (e.g., 30%). Doing so would include more partners even if all of those partners are not present in all farms. This would answer the question: does core microbes tend to co-occur with more or less phylogenetically related microbes across different farms (i.e., whether they are phylogenetically conserved across farms) – which I think is what the authors would like to answer. 

Didn't understand. Think about it later.

> As an addition to the UniFrac distance, the authors could also simply replace ASV ids with their taxonomic affiliation, i.e., compute Jaccard on the genus, family and phylum level. This could help pin-point the taxonomic level at which this particular pattern emerges.

Do this analysis and respond. But remember that the ASVs do not provide reliable data on taxonomy. [[#^5b208c]]

> Am I wrong to think that the above could generate multiple meta-co-occurrence network, depending on the order which you include farms as layers? For example, if the sequence of farms was: {UK1, UK2, IT1, IT2, IT3, SE1, FI1}, and if local processes dominated, then perhaps {UK1 and UK2}, {IT1, IT2 and IT3} and {SE1 and FI1} may form their own meta-co-occurrence network. OR is it the case that links between layers/farms does not have to go through all layers/farms but can jump? E.g., in the sequence above, there can be a link from ASV i in UK1 to IT3 and from IT3 to FI1 (in this case, ASV i would not be present at 80% prevalence in UK2, IT1, IT2 and SE1)?

That argument would have been correct if layers were ordererd. There is no order in layers and interlauer links.

> I think there may be more value in utilizing the counts rather than converting the data into presence/absence (as not all zeroes in sequencing data are the same [1]). Also converting counts into presence/absence is not a remedy against the compositional nature of 16S rRNA sequencing (i.e., not a quick fix). I am therefore suggesting, perhaps as a supplementary analysis, to use any of the compositionally robust tools to compute/build correlation networks [e.g., 2-4].

This is crazy analysis. See if we can build a correlation network based on counts. [[#^ce7619]]

> For farm networks, it could be informative to run a community detection algorithm. Then, for each farm look e.g., into the taxonomic composition of each identified community. If the authors have access to more cow phenotypes, they could also color nodes in each community based on whether the focal ASV was differentially abundant in e.g., cows on antibiotics vs no antibiotics. Then across farms, see if the same communities are found. 

We will calculate the taxonomic composition of modules. [[#^65f373]]. The phonotype analysis will be difficult to do because cows are not represented, and microbes can be in multiple cows.

> To test the hypotheses outlined in Fig. 4, I think the authors could use the normalized mutual information (NMI) criterion. NMI ranges between 0 and 1, where 0 indicates complete dissimilarity between expected modules and observed modules, and 1 indicates that the observed modules contain only nodes corresponding to the focal hypothesis.

Great idea, we can do this analysis [[#^9b9dfd]].

> A way of actually quantifying the effect of host genetics may be to use ANPAN (https://github.com/biobakery/anpan; browseVignettes("anpan"))

Keren will answer.

> If you find a pattern of phylogenetic conservatism, this does not necessarily equate biotic interactions. Even if ASV i tend to have the same partners across farms, this can still be due to environmental filtering, as host environments and diets etc. are very similar in all farms. Of course, if you actually could quantify biotic interactions (e.g., using gLV on time-series), then these could be conserved across farms, but using co-occurrences (on 16S rRNA gene sequence data!), you cannot never ever equate your patterns to biotic interactions(!)

Add this to the discussion
## Smaller thoughts

- ASVs cannot be equated to microbial strains. The taxonomic depth you achieve with 16S rRNA gene sequencing is not at the level of microbial strains (usually only to genus level at best).

- Food with the same nutritional value can still be metabolized by very different microorganisms. Hence maize and grass silage may opt for very different microbial communities even if the nutritional value for the host is similar. 

- While Perlman et al., (2022) is a paper on core microbiome, they did not coin the concept or idea. Please also refer to earlier work on this concept. 

- Unclear what “(…) DADA2 using default parameters as pre-merged reads” means. 

### References:     
[1] https://doi.org/10.1016/j.csbj.2020.09.014 
[2] https://doi.org/10.1371/journal.pcbi.1002687 
[3] https://doi.org/10.1371/journal.pcbi.1004226 
[4] https://doi.org/10.1038/s41598-017-16520-0


# Revision road map

## Writing

> I think the biggest issue is that the network analyses aren't very well motivated by the authors' hypotheses (which, moreover, are quite vague). 

Present an overarching hypothesis that motivates the study.
Improve or reiterate the hypotheses that are specific to analyses. I do not agree that the hypotheses are vague. There is even a figure with alternative hypotheses.

> First of all, I would not call a farm-level co-occurrence network "local", each cow having its own local community the network is then already a meta-community. Second, while the links between microbes in networks are interpreted as shared abiotic and biotic selection pressure, the links between farms are much more elusive.

> However, interlayer links in the rumen multilayer network are much more abstract, and the relevant local and non-local processes that might inform rumen multilayer network structure are not really introduced or discussed; the reader is left with an ill-defined dichotomy of "local" versus "non-local" that somehow encompasses both process and structure but is never completely explained in the case of rumen networks.

Clarify the definition of local vs non-local. Describe the processes that affect each of them explicitly. Improve the interpretation of interlayer links. Maybe try analysis without #interlayer

> The initial use of "co-occurrence" is also confusing. This is because rather than the conventional interpretation (two things occurring at the same place at the same time) the authors really mean an increased *chance*, compared to general system prevalence, of seeing two microbial ASVs occurring together.

Make clear that co-occurrence must be calculated with chance, because there is always a possibility of random co-occurrence.


## Analysis

### Transitivity
^452fff

>  In other words, instead of looking for cyclic closure (closing of triangles) among A, B, and C, why not see if prob(A and B and C) > prob(A) x prob(B) x prob(C).

This analysis tests if the co-occurrence of three microbes is larger than whati s expected if their cooccurrence was random. Do this analysis. The analysis is at the cow level within a farm. so:

$P(i)=N_C^i/N_T$

Where $N_C^A$ is the number of cows $i$ occurs in the farm.

$P(ijk) = N_C^{ijk}/N_T$

In R, you can find all the combinations of 3 unique elements from a set using the `combn` function. The `combn` function generates combinations of the elements of a vector. Here is an example of how you can use it:

Suppose you have a vector `v` and you want to find all the unique combinations of 3 elements from this vector. You would use `combn` like this:

```R
v <- c(1, 2, 3, 4, 5)  # Example vector
combinations <- combn(v, 3)
print(combinations)
```

This will give you a matrix where each column represents a combination of 3 elements from the vector `v`.

If you want to perform some operation on each combination, you can pass a function to the `combn` function. For example, to sum each combination:

```R
v <- c(1, 2, 3, 4, 5)  # Example vector
combn(v, 3, FUN = function(column) sum(column))
```

This will apply the `sum` function to each column of the combination matrix.

### Partner fidelity
^5b208c
- Calculate using taxonomy at different levels: phylum to species. Try Bray-Curtis for quantitative beta-diversity.

### Taxonomy
^65f373
- Calculate the taxonomic composition of modules. Calculate if we find non-random composition of taxonomic units in modules.

### NMI
Calculate the NMI between the observed module composition and each of the three hypotheses. ^9b9dfd

### Genetic analsysis
Keren
### Count data
^ce7619
Try build a correlation network using the count data. Based on the literature suggested by the reviewer.

### Modularity
Try modularity with an 80% threshold as suggested by reviewer 2