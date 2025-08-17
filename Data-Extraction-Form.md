Data to be extracted | Notes to reviewer
-- | --
Title of study | String field
Authors | String field
Year of publication | Numeric field
Study objective clearly stated? | Boolean (Yes/No)
Are there enough data to assess the validity of the findings? If not, what is missing? | Free text
DSL name | String field
Does the study propose or use a DSL? | Categorical (Propose / Use / Both)

Question | DSLs for Functional Tests | Notes to reviewer
-- | -- | --
RQ01 | Application domains of the DSL | String field
RQ02 | DSL features | String field
RQ03 | Technologies and notations used in DSL development | String field
RQ03 | DSL type (e.g., textual/graphical) | String field
RQ04 | Techniques/approaches/methods used to support test coverage | String field
RQ05 | How SUT input data are specified, represented, or managed | String field
RQ06 | Reported benefits of using DSLs | String field
RQ06 | Reported drawbacks of using DSLs | String field
RQ06 | Reported research trends in DSL use | String field
All | Other relevant comments about the study | Free text


### Mapping between Research Questions (RQs) and Data Extraction Form

RQ ID | Research Question | Related Data Extraction Fields
-- | -- | --
RQ01 | In which application domains are DSLs applied to support functional software testing? | - Application domains of the DSL
RQ02 | What functional features do DSLs provide to support functional software testing? | - DSL features
RQ03 | What technologies, frameworks, and notations are used to develop DSLs that support software testing? | - Technologies and notations used in DSL development  - DSL type (e.g., internal/external, textual/graphical)
RQ04 | What techniques or approaches do DSLs employ to support test coverage in functional software testing? | - Techniques/approaches/methods used to support test coverage
RQ05 | How do DSLs support the specification or management of test input data in functional software testing? | - How SUT input data are specified, represented, or managed
RQ06 | What benefits, drawbacks, and research trends are reported regarding the use of DSLs to support functional software testing? | - Reported benefits of using DSLs  - Reported drawbacks of using DSLs  - Reported research trends in DSL use


To ensure that the research questions (RQs) are systematically and consistently addressed, each RQ was explicitly mapped to one or more fields of the data extraction form. This alignment guarantees that the information collected from each primary study directly contributes to answering the RQs.

* RQ01 (application domains): answered through the extraction of the application domains of the DSL, which indicates the contexts or problem areas where DSLs are applied to support functional software testing.
* RQ02 (DSL features): addressed by collecting the functional features explicitly described in each study, highlighting the capabilities and scope of the proposed or applied DSLs.
* RQ03 (technologies and notations): supported by extracting two fields: technologies and notations used in DSL development and the DSL type (e.g., internal vs. external, textual vs. graphical). These fields enable an in-depth understanding of the technological foundations of each DSL.
* RQ04 (test coverage techniques): answered by extracting the techniques, approaches, or methods reported in the studies to support test coverage in functional software testing.
* RQ05 (test input data): addressed by recording how SUT input data are specified, represented, or managed within the DSL models.
* RQ06 (benefits, drawbacks, and trends): answered by three separate fields in the extraction form: reported benefits, reported drawbacks, and reported research trends related to the use of DSLs in functional software testing.

This structured mapping ensures traceability between the research questions and the extracted data, strengthening both the transparency and reproducibility of the study.