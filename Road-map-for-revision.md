# Story

Non-random transitivity indicates that microbes tend to form local interactions more than expected if they were radomly distirbuted across cows. In turn, local clustering can lead to emergence of groups, in which microbes interacting with microbes who themsleves interact with similar microbes. Because microbes tend to conserve interaction parters across farms, the compositino of these groups should be similar across farms when compared to random placement of microbes in those groups. High and non-random NMI between groups of different farms indicates that similar processes operate in different farms, generating the patterns we see. So, despite overall different structures between networks, the emergeing groups are similar. However, we can also view this system as a metacommunity using partner fidelity, which is an indication to how similar coocurrence links are between farms. When we do so, we find that in general, each farm tends to cluster in its own module. This indicates that processes that operate at local level contribute to structure more than the partner fidelity. However, when these local network emerge they are gioverned by similar rules (SBM).

Figures: https://assets.adobe.com/id/urn:aaid:sc:AP:e7b71fbc-d826-43de-a1ba-18843c0421cc?view=difile
New results: https://docs.google.com/presentation/d/1w8sMbhFUc9pUTFs-8U1wJUNsG5DMJP2qAXpyT6cjxgw/edit?usp=sharing

# Some to-dos

- Repeat analysis for thresholds 5, 10, 20%
- SI figure: link desnsity
- SI figure: transitivity
- SI figure: partner fidelity



<!--
### Cow level

**H1:** These processes generate non-random co-occurrence
**P1:** Probability of obtaining observed links will be higher than that obtained by a random placement of microbes in cows.

**Analysis**: For each observed link, calculate the number of times it appears in shuffled networks. From that calculate the significance of its non-random appearance.

**Output**: For each farm, a histogram with the p-values.
-->


#



### Farm level
**H1**: because co-occurrence also results from microbial interactions and dependency (for example via cross-feeding or metabolite sharing), clusters of microbes that co-occur with other microbes should emerge.

<!--
**P1**: We predict that within each farm, such mesoscale group structure will be different from group structures obtained when microbes are randomly distributed across cows.
-->

**P1** The NMI between SBM groups will be high between farms, because the same microbes depend on each other in the same way at different farms. The NMI should be correlated with Jaccard across farms; that is, farms that dshare microbes will also share the way in which those microbes are distributed across groups.

**Analysis**: 
1. SBM on each observed farm network 
2. NMI on all microbes
3. NMI on overlapping microbes between farms
4. Mantel Jaccard vs NMI

<!--
**Output** 1: Number of groups in each farm *should be more than 1*
**Output** 2: Histogram of number of groups of the shuffled networks + a vertical line for the observed number.
Output 3 (maybe): NMI between the observed grouping and each of the 500 networks (total 500 comparisons per farm).
-->


**H3+P3**: The overall structure of each network will be different than random.
**Analysis**: https://chat.openai.com/share/eb8bb0c7-9fd7-4e5a-ba90-139a35851d1a
**Output**: PCA-like plot with 500 points + one for the observed.

### Interfarm level

**H4**: The environmental conditions microbes experience vary across farms (cows differ in breed, diet or housing conditions across farms). Therefore, the partners of a microbe $i$ can vary across farms . 

**P4**: Because co-occurrence also results from microbial interactions, we expect that microbes will conserve their co-occurrence partners across farms more than expected by chance.

**Analysis**: 
- Partner fidelity with Jaccard, 
- Unifrac
- Bray-Curtis for quantitative beta-diversity using taxonomy at different levels: genus, family, order.

**Output**:
- Histograms of $P^J_j$, $P^U_j$ and $P^T_j$
- z-score pie charts

**H5**: At the mesoscale level, non-random partner fidelity should result in similar grouping of microbes in different farms. In addition, these groups should be more similar in farms with similar conditions. 

**P5**: the group composition should be more similar between farms where the genetic breed is similar. For example: the groups found in FI should be more similar to those in SE than in the UK farms.

**Analysis**: NMI on groups between farms.
**Output**: matrix of pairwise NMI values between farms.

H6+P6:  The quantification of partner fidelity further allows us to encode the interlayer links in the meta-co-occurrence network. Partner fidelity (interlayer process) and co-occurrence (intralayer process) are intertwined. High interlayer link weights indicate that microbes tend to conserve their partners; hence, interactions (e.g., cross-feeding) are likely to play a role in determining co-occurrence. We hypothesized that the structure of the entire meta-co-occurrence network contains signatures that correspond to the scale at which the major factors that determine co-occurrence operate \textit{hypothesis H4}. We elaborate on this hypothesis in detail in Fig.~\ref{fig:hypothesis}.

**Analysis**:

#### Taxonomy
^65f373
- Calculate the taxonomic composition of modules. Calculate if we find non-random composition of taxonomic units in modules.

#### NMI
Calculate the NMI between the observed module composition and each of the three hypotheses. ^9b9dfd

