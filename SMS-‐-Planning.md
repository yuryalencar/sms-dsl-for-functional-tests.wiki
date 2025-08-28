### Scope and Objectives
* Identify the application domains where DSLs are employed and describe their key features.
* Examine the technologies reported in the literature for building DSLs.
* Assess the extent to which DSLs provide support for test coverage and automation.
* Examine how DSLs support the representation, generation, and management of test data.
* Synthesize the reported benefits, limitations, and open challenges in the field.

### Research Questions
| ID | Research Question |
| ------------- | ------------- |
| RQ01 | In which application domains are DSLs used to support functional software testing? |
| RQ02 | Which functional features are provided by DSLs to support functional software testing? |
| RQ03 | Which technologies, frameworks, and notations are employed in the development of DSLs for functional software testing? |
| RQ04 | Which techniques or approaches are employed by DSLs to support test coverage in functional software testing? |
| RQ05 | Which mechanisms do DSLs provide to specify or manage test input data in functional software testing? |
| RQ06 | Which benefits, drawbacks, and research trends are reported on the use of DSLs for functional software testing? |

### Study Selection Strategy
After retrieving the initial set of studies from the digital libraries and snowballing process, a multi-stage selection procedure was applied to ensure that only relevant and high-quality studies were included in the final corpus:

1. Pre-selection (Title, Abstract, and Conclusion Screening)
* Titles, abstracts, and conclusions were read to filter out studies that clearly did not propose or apply a DSL for functional software testing.
* At this stage, a study was retained if it satisfied at least one inclusion criterion. However, if it matched any exclusion criterion, it was discarded immediately.

2. Full-text Screening
* All studies passing the pre-selection phase underwent a complete reading.
* The objective of this stage was to verify relevance and to extract sufficient information to answer the Research Questions (RQs).
* The data extraction form defined in this protocol was used to guide the process.

3. Quality Assessment
* Studies were also evaluated against a set of quality assessment questions designed to assess methodological rigor, contribution clarity, and relevance.
* Quality scores were not used to exclude studies outright but to weigh their contribution to the synthesis.

4. Exclusion during Full Reading
* Studies could still be excluded during the full-text reading phase if any exclusion criteria became evident.


#### Selection Criteria
| ID | Inclusion Criteria | Applied execution
| ------------- | ------------- | ------------- |
| IC01 | The study must explicitly propose, describe, or apply a Domain-Specific Language (DSL) to support functional software testing. | 2018, 2023, 2025 |

| ID | Exclusion Criteria | Applied execution |
| ------------- | ------------- | ------------- |
| EC01 | Studies not written in English. | 2018, 2023 and 2025 |
| EC02 | Studies that only mention DSLs superficially without proposing, applying, or evaluating one for functional testing. | 2018, 2023, 2025 |
| EC03 | Duplicated publications (e.g., technical reports and later journal extensions — the most complete version was retained). | 2023, 2025 |

### PICOC
To guide the planning of this Systematic Mapping Study (SMS), we adopted the PICOC framework (Population, Intervention, Comparison, Outcome, Context). The elements are defined as follows:
* **Population:** Studies that propose or apply a Domain-Specific Language (DSL) in the context of functional software testing, retrieved from digital libraries and complemented by backward and forward snowballing.
* **Intervention:** DSLs specifically designed or applied to support functional testing tasks, including their reported features, benefits, and limitations.
* **Comparison:** Not applicable in this SMS, as the objective is to consolidate knowledge rather than directly compare approaches.
* **Outcome:** A systematically identified set of DSLs for functional testing, synthesized according to their main features, benefits, drawbacks, and emerging trends, to address the defined RQs.
* **Context:** Studies conducted in both academic and industrial settings, when documented in the analyzed publications.

> The adoption of the PICOC framework ensures that the planning of this SMS is systematic, transparent, and reproducible. Clearly defining the Population, Intervention, Outcome, and Context helps delimit the scope of the study and align it with established guidelines for secondary studies (e.g., Kitchenham et al., 2007; Petersen et al., 2015). The explicit decision not to include a Comparison dimension reflects the mapping nature of this work, which aims to provide an overview of the state of the art rather than evaluate or benchmark competing solutions. This structured approach strengthens the validity of the search strategy and facilitates the traceability of methodological decisions.

| PICOC Element | How we treated it in our SMS | Our justification |
| -- | -- | -- |
| Population | Not included in the string | Population = "all studies proposing/using DSLs for functional testing". This is too broad/general to encode as keywords. Including terms like “study”, “experiment”, “case study” would over-restrict results and risk missing relevant papers. |
| Intervention | Included | We added Functional Testing and its synonyms → good, this captures the actual testing perspective. |
| Comparison | Not included | We are not comparing approaches/tools; SMS does not require direct comparisons. Excluding it is justified. |
| Outcome | Included | We added DSL/DSML synonyms → good, ensures focus on Domain-Specific Languages. |
| Context | Not included | Since both academic and industrial studies are in scope, any “context filter” (like case study, industry, academic) would be too restrictive. Better to capture them in inclusion/exclusion screening, not in the string. |

> In designing the search string, only the Intervention (functional testing) and Outcome (DSLs) elements of PICOC were operationalized into keywords. The Population (all studies), Comparison (not applicable), and Context (academic and industrial) were considered too general or irrelevant for effective keyword construction and were instead addressed during the study selection phase.

#### Keywords and Synonyms

| Keyword | Synonyms | Related to |
| ------------- | ------------- | ------------- |
| Domain-Specific Language | DSL, DSML, domain specific language, domain-specific language, domain specific modeling language, domain-specific modeling language, domain specific programming language, domain-specific programming language | Outcome|
| Functional testing | functional test, functional testing, black box test, black-box test, black box testing, black-box testing, regression test, regression testing, acceptance test, acceptance testing, specification-based test, specification-based testing, requirements-based test, requirements-based testing, behavioral test, behavioral testing | Intervention |

> Following reviewer recommendations, additional synonyms such as “specification-based testing,” “requirements-based testing,” and “behavioral testing” were included to improve coverage and reduce the risk of missing relevant studies.

#### Search String

| Base Search String |
| ------------- |
| (("DSL" OR "DSML" OR "domain specific language" OR "domain-specific language" OR "domain specific modeling language" OR "domain-specific modeling language" OR "domain specific programming language" OR "domain-specific programming language") AND ("functional test" OR "functional testing" OR "black box test" OR "black-box test" OR "black box testing" OR "black-box testing" OR "regression test" OR "regression testing" OR "acceptance test" OR "acceptance testing" OR "specification-based test" OR "specification-based testing" OR "requirements-based test" OR "requirements-based testing" OR "behavioral test" OR "behavioral testing")) |

#### Sources

|Source Name | URL 
| ---------- | -- | 
| ACM Digital Library | https://dl.acm.org |
| IEEE Digital Library | https://ieeexplore.ieee.org |
| Science Direct | https://www.sciencedirect.com |
| Scopus | https://www.scopus.com |
| Springer Link | https://link.springer.com |
| EI Compendex | https://www.engineeringvillage.com |