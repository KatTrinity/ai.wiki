[Data Smells.pdf](https://github.com/user-attachments/files/23003487/Data.Smells.pdf)

Here’s a concise bullet-point summary of the provided passage:

* **AI adoption:** Applications like autonomous driving and predictive maintenance have surged in recent years.
* **Core challenge:** AI systems are highly **data-dependent**; poor-quality data causes abnormal behavior, false decisions, financial loss, or even harm.
* **Data quality problems:** Research shows data issues are **widespread** in AI systems and a major source of **technical debt**.
* **Data validation needs:** Ensuring data quality requires **context-specific validation rules** (schemas or constraints), but this is labor-intensive given growing data volumes.
* **Previous proposal:** Use **potential data issues** (not confirmed errors) to guide validation in a **risk-driven** way.
* **“Data smells” concept:**

  * Inspired by **code smells** in software engineering (symptoms of poor design that can lead to bugs).
  * **Data smells** are context-independent indicators of suspicious values, patterns, or representations.
  * They arise from violated best practices in data handling or management (e.g., missing catalogs, wrong operation order).
  * They can lead to misinterpretation, hinder maintenance, and contribute to **technical debt** and **data-induced bugs**.
* **Research gap:** Prior work mainly focused on **actual data errors**, not on defining or categorizing these **potential issues**.

Here’s a clear bullet-point summary of that passage:

* **Origin of the term “data smells”:**

  * First mentioned by **Harris (2014)**, who emphasized the need to critically examine data before analysis.
  * Examples: large standard deviations and double-counted records.
  * Harris did **not** provide a formal definition or comprehensive list.

* **Early use in data journalism:**

  * **Iubel (2014)** listed **13 data smells** for data journalism on GitHub.
  * His examples lacked structure and clear definitions, but some (“unusable data”) are broadly applicable beyond journalism.

* **Academic usage:**

  * **Sharma et al.** used the term as part of *database smells* (alongside schema and query smells).
  * Their definition was **vague**, illustrated with only a **single example**.

* **Related terminology in literature:**

  * Many works discuss data issues under different names: *dirty data*, *data error*, *data defect*, *data anomaly*, *data quality problem*.
  * Overviews of general data quality and cleaning: [4, 27].

* **Closest related work — “Data Linter” (Hynes et al., 2017):**

  * Tool to detect **potential issues in ML training data**.
  * Introduced **data lints** — rules identifying suboptimal data feature representations.
  * **Differences from data smells:**

    1. Data smells are broader, addressing **causes and consequences** of data quality issues.
    2. They are **domain-independent**, while data lints target ML features.
    3. This paper defines **36 data smells** vs. **13 data lints**.
    4. Six of the 36 smells can also be detected by the Data Linter tool.

* **Spreadsheet-related research:**

  * **Barowy et al.** proposed detecting erroneous spreadsheet values by analyzing their **impact on results**.
  * **Cunha et al.** created a **catalogue of spreadsheet smells** (e.g., Reference to Empty Cells, Standard Deviation smell).
  * Their focus is **spreadsheet-specific**, limiting general applicability.

* **Taxonomies of data issues:**

  * **Kim et al. (2015)** grouped “potential” issues as *not missing, not wrong, but unusable* (e.g., abbreviations, homonyms).
  * **Josko & Wöß (2017)** listed “less severe” data defects that don’t break systems directly but may **spread errors**.
  * **Kasunic (2018)** defined *data anomalies* as possibly erroneous but sometimes legitimate under unusual conditions — close to the concept of data smells.

* **Related modern perspective:**

  * **Sambasivan et al. (2021)** introduced **data cascades** — chains of negative downstream effects from data issues in AI systems.
  * Similar origins (low valuation of data quality) but:

    * **Data smells** = potential, engineering-level indicators.
    * **Data cascades** = high-level systemic concept.

* **Summary insight:**

  * The **idea of potential data issues** is not new, but prior work lacks a **formal definition** and **generalizable catalogue**.
  * This paper fills that gap by offering a **comprehensive and structured concept of data smells**.

Here’s a concise bullet-point summary of that passage:

---

### **Definition of Data Smells**

* **Data smells** represent **latent data quality issues** — problems that exist but are **not yet obvious**.
* They are **context-independent** indicators based on data values that point to potential future problems.
* Typically arise from **poor practices** in data management or generation.
* May lead to **future data processing errors** or system maintenance challenges.

---

### **Main Characteristics**

* **Moderate degree of suspicion:**

  * Indicated by *moderately suspicious* patterns (e.g., “New York” – ambiguous between city or state).
  * Harder to identify than obvious errors.

* **Context-independence:**

  * Not tied to a specific domain or use case; can appear in any data-driven system.

* **Caused by poor practices:**

  * Stem from violations of best practices (e.g., skipping tests, ad-hoc data handling).
  * Can originate from flawed data generation, acquisition, or processing (e.g., redundant schemas).

* **Future consequences:**

  * Increase risk of downstream problems such as misclassification or type conversion errors.
  * Effects are often **uncertain**, **delayed**, and **indirect** (manifest later in system evolution).

---

### **Relation to Other Data Quality Issues**

* Based on **Ge & Helfert’s (2014)** classification:

  * **Context-dependent issues:** true *data errors* requiring domain knowledge (e.g., “2.8 siblings”).
  * **Context-independent issues:** include missing values, duplicates, synonyms, etc.
* This paper **subdivides context-independent issues** into:

  1. **Obvious issues** – easily spotted, highly suspicious (e.g., “New Yorc Zity”).
  2. **Latent issues (data smells)** – subtle, ambiguous indicators (e.g., “New York”).

---

### **Comparison with Other Issue Types**

* **Obvious Data Quality Issues:**

  * High suspicion, visible at first glance.
  * Easily found via profiling/statistics.
  * Similar potential consequences as data smells but much easier to detect and fix.

* **Data Errors:**

  * **Context-specific** and directly violate ground truth.
  * Consequences are **immediate and inevitable**.
  * Causes are varied (e.g., sensor failure, constraint violations).
  * By contrast, data smells are **context-free** and probabilistic indicators of risk.

---

### **Example & Analogy**

* “New York” is a **data smell**, but becomes a **data error** if the context only allows *country names*.
* Analogy to **code smells**:

  * Not bugs themselves, but **symptoms of poor design** that may lead to future issues (e.g., high maintenance costs).

---

**In summary:**
Data smells are **latent, context-independent warnings** of poor data practices that might cause **future data errors or quality degradation**, much like code smells hint at future software bugs.


Here’s a structured bullet-point summary of the passage:

---

### **Goal & Method**

* **Objective:** Develop a **comprehensive catalogue of data smells**.
* **Approach:** Conducted a **Multivocal Literature Review (MLR)** — includes both **academic and grey literature** (e.g., blogs, books, data-quality tools like WinPure and QuerySurge).

---

### **Review Process**

* **Keyword search:** Used terms such as *“suspicious data”* and *“potential data errors”* in Google Scholar and Google.
* **Effort-bounded stop rule:** Reviewed only the first **five pages (≈50 hits)** per keyword, continuing only if relevant results appeared on the fifth page.
* **Scope:** Reviewed **over 400 sources**, excluding those unrelated to **latent data issues**.
* **Snowballing:** Applied **forward and backward citation searches** to expand relevant sources.
* **Extraction:** Collected all **latent data issues** into a spreadsheet; also included **subtle errors** from established taxonomies to avoid terminology gaps.

---

### **Data Selection & Coding**

* **Filtering criteria:**

  * Retained only issues showing **moderate suspicion** and **context-independence**.
  * Evaluated both **syntactic** (unusual formats, data types) and **semantic** (implausibility) suspicion.
  * **Excluded obvious issues** detectable via basic profiling or descriptive stats.
* **Coding process:**

  * Used **inductive coding** to assign descriptive labels to remaining issues.
  * Synthesized and refined into **36 data smells** using intuitive names for practitioners.
  * Applied a **second, deductive coding cycle** to confirm consistency and reliability.

---

### **Classification Scheme**

* Grouped the 36 smells by **data-quality characteristics** they violate.
* Inspired by **Ganesh et al. (software design smells)** and adjusted terminology for **practitioner clarity**.
* Final classification:

  1. **Believability Smells**
  2. **Understandability Smells**
  3. **Consistency Smells**

---

### **Examples from the Catalogue**

#### **1. Believability Smells**

* Concern **semantically implausible values**—data that seem unlikely or fabricated but remain readable/interpretable.
* **Example – Dummy Value:**

  * Use of substitute placeholders like **“999”**.
  * May indicate a **missing or invalid entry** (e.g., age = 999).
  * Interpretation depends on context (e.g., valid emergency number vs. nonsensical age).

#### **2. Understandability Smells**

* Involve **ambiguous or inappropriate use of characters, formats, or data types**, making data hard for humans or software to interpret.
* Two subtypes:

  * **Encoding Smells:** Wrong or unclear data type usage.

    * *Example – Integer as String:* `"5"` stored as text causes arithmetic errors (e.g., addition fails).
  * **Syntactic Smells:** Poor or inconsistent formatting.

    * *Example – Small Number:* Repeated multiplication of small decimals (e.g., `0.02 * 0.02`) causes rounding or underflow errors.

#### **3. Consistency Smells**

* Arise from **inconsistent syntax or representation** within related data.
* **Example – Abbreviation Inconsistency:**

  * Using both *Doctor Hill* and *Dr. Hill* can break NLP or text-matching systems.

---

### **Outcome**

* Resulted in a **validated catalogue of 36 data smells**,
  organized by **Believability, Understandability, and Consistency**,
  each with definitions and examples (full list available online).
Here’s a clear, section-by-section bullet summary of that passage:

---

### **5.1 Causes of Data Smells**

#### **5.1.1 Data Management**

* Poor **data collection or preparation** practices create data smells:

  * Careless data entry, inconsistent collection, poor transformations.
* **Missing documentation** (no lineage, no data dictionary) or **poor communication** among stakeholders introduces subtle issues.
* **Incomplete metadata** can mislead engineers → incorrect processing logic → smelly data.
* Studies confirm that **poor data practices** and **data mismatches** are key problems in AI systems.

#### **5.1.2 Data Handling**

* **Error-prone data-handling code** frequently causes subtle issues.
* Example: not specifying a format when converting `"2021-01-01"` → `datetime` produces an unintended **Date as Date/Time** smell (`"2021-01-01 00:00:00"`).
* **Method chaining** hides intermediate results, making such errors harder to detect.
* These problems often go unnoticed until later pipeline stages.

#### **5.1.3 Data Source Quality**

* **Intrinsic source flaws** can embed smells before data even reaches downstream systems.

  * Example: same column name used across tables with different data types → encoding inconsistencies.
* Smelly data may already exist **at the source**, not just from later transformations.

---

### **5.2 Consequences of Data Smells**

#### **5.2.1 Defects and Failures**

* Data smells can lead to **interpretation errors** in downstream components:

  * Example: one instance of `"5"` stored as string in a large dataset can cause **wrong type inference** (e.g., string instead of integer).
  * Leads to conversion errors or faulty operations (e.g., adding strings, concatenating numbers).
* Smells can corrupt **knowledge generation** in ML systems:

  * Continuous-learning systems may **retrain on smelly data**, degrading model accuracy over time.
  * Example: casing smell (`"US"` vs. `"us"`) alters predictions when models retrain on inconsistent data.
  * Neural networks are **especially vulnerable** due to high plasticity.
* **Feedback loops** amplify the problem: smelly outputs feed back as inputs → **data cascades** and gradual performance decline.

#### **5.2.2 Development and Maintainability**

* Smells require extra **data-cleaning or preprocessing code** (e.g., lowercasing text).

  * Such code is often **error-prone**, **hard to read**, and adds **technical debt** (“pipeline jungles”).
* Reduces **comprehensibility** for developers and maintainers.
* Causes **misunderstandings** of data semantics:

  * Example: ambiguous timestamps (“08:00” without AM/PM) → misinterpreted model logic when shift work is introduced.
* Overall, data smells **increase maintenance cost** and **risk of new errors**.

#### **5.2.3 Real-Life Examples**

* **Oncology Expert Advisor (IBM Watson):**

  * AI clinical system failed due to **latent data quality issues** (acronyms, shorthand, inconsistent writing).
  * Project ultimately **cancelled in 2016**.

* **COVID-19 Software Projects:**

  * Empirical study found **data bugs** (second most common bug type) often linked to **smelly data**.
  * Examples:

    * Web crawler with **Suspect Date/Time Interval** smell.
    * **Ambiguous Value** smell — differing district names from official sources caused inconsistent results.

---

**In summary:**
Data smells arise from **poor data practices**, **fragile handling code**, and **inconsistent sources**, leading to **interpretation errors**, **model degradation**, **technical debt**, and **real-world software failures** in AI systems.

Here’s a detailed yet concise bullet-point summary of the passage:

---

### **Relationship Between Data Smell Detection and Data Validation**

* **Data validation** is essential in AI systems since algorithms depend heavily on input data quality.
* It relies on **context-specific rules and constraints** to detect actual data errors.
* Validation tools (e.g., **Amazon Deequ**, **TensorFlow Data Validation [TFDV]**) aim for **high precision and real-time alerts**.

---

### **Why Data Smell Detection Should Be Decoupled**

* **1. Excessive Alerts:**

  * Data smell detection generates **many potential issue warnings** due to its **broad, context-independent** approach.
  * Determining whether a smell is problematic requires **manual review** and contextual analysis, contradicting validation systems’ goal of **precise, actionable alerts**.

* **2. Performance Concerns:**

  * Continuous smell detection adds **latency** to AI systems.
  * High-frequency, real-time smell checks are **unsuitable** for production environments.

* **Conclusion:**

  * Data smells ≠ data errors → not appropriate for real-time validation.
  * The goal is **not immediate correction**, but **root-cause identification and refactoring**, similar to **code smell elimination** in software engineering.

---

### **Proposed Approach: Offline Detection**

* Detect smells **outside production systems** to avoid performance impact.
* Introduce two key **metrics** for prioritization:

  * **Data Smell Strength:**

    * Likelihood that a value/pattern is flagged as suspicious (based on thresholds/hyperparameters).
    * Example: number of contiguous characters required to detect a *Long Data Value* smell.
  * **Data Smell Density:**

    * Proportion of smelly instances in a column/attribute.
    * Example: a column is considered “smelly” if ≥10% of its rows exhibit a smell.

---

### **Tool Evaluation and Development**

* Existing tools reviewed: **OpenRefine, WinPure, Deequ, TFDV, Data Sentinel, MobyDQ, Data Quality Toolkit, Data Quality Advisor, Great Expectations**.
* **Findings:**

  * Most tools focus narrowly (e.g., outliers) or have limited built-in checks.
  * None could detect most proposed smells → developed **custom tools**.

---

### **Detection Approaches**

* **Rule-Based Detection Tool:**

  * Built on **Great Expectations** (extensible validation framework).
  * Detects smells like *Long Data Value*, *Casing*, *Integer as String*, *Floating Point Number as String*, *Integer as Floating Point Number*.
  * Features:

    * GUI for uploading CSVs.
    * Adjustable suspicion thresholds or fully customizable parameters.

* **Machine Learning–Based Detection Tool:**

  * Uses multiple ML and NLP methods:

    * **Word2Vec (Gensim)** → *Synonym Smell*.
    * **Dedupe Library** → inconsistency smells (*Casing, Spacing*).
    * **Keras (LSTM, autoencoders)** → *Ambiguous Date/Time Format*, *Date/Time Format Inconsistency*.
  * GUI-enabled, CSV input, models can be **retrained on user data**.
  * Trained and calibrated on **public datasets** for broad applicability.

---

### **Evaluation on Real-World Data**

* **Test setup:**

  * Applied both tools to **246 Kaggle datasets** (CC0-licensed).
  * ~2,000 columns and **42 billion rows** analyzed; majority (1,130) were strings.
  * 50% of column types had >41,500 rows.

* **Results:**

  * Most datasets (≈120) had **3–5 smelly attributes**.
  * 45 datasets had >10 smelly attributes; 3 had none.
  * Indicates a **manageable frequency** of data smells in real-world data.

* **Examples:**

  * **Ambiguous Date/Time Format:** unclear short date formats or missing years in COVID-19 datasets.
  * **Date as Date/Time Smell:** date columns with unnecessary time suffixes (“00:00:00”).

---

### **Practical Use Cases**

* **Engineering Phase:**

  * Detect smells before deploying validation systems → early identification of bad data sources.
  * Helps prioritize **validation coverage** using *Smell Density* or feature importance.
  * Reveals subtle logic errors or pipeline issues missed by standard QA.

* **Production Phase:**

  * Periodic smell detection on **archived data** reveals latent issues missed by live validation.
  * Enables **root-cause analysis** or refinement of validation rules.
  * Prevents **model degradation** or **cross-system contamination**.

---

### **Overall Impact**

* Offline data smell detection:

  * **Reduces technical debt.**
  * **Improves data quality** and long-term maintainability in AI-based systems.
  * Functions as an **early warning and refactoring tool** for data pipelines, complementing (not replacing) real-time validation.

Here’s a concise bullet-point summary of the **Conclusions** section:

---

### **Main Goals**

* The paper had **two primary aims**:

  1. **Conceptualize latent data quality issues** as *data smells*—analogous to *code smells* in software engineering.
  2. **Highlight the significance** of *smelly data* in AI-based systems, which are often neglected but pervasive.

---

### **Key Contributions**

* **Defined and characterized** data smells, including their **main properties** and a **comprehensive catalogue**.
* **Analyzed causes and consequences** of data smells in AI systems:

  * Poor data management and handling practices lead to smelly data.
  * Data smells can degrade system accuracy, functionality, and maintainability.
* **Provided real-world case studies** illustrating impact:

  * **IBM’s Oncology Expert Advisor (OEA)** — project failure due to latent data issues.
  * **COVID-19 software projects** — data bugs linked to inconsistent or ambiguous data.

---

### **Detection & Evaluation**

* Proposed two **decoupled detection approaches**:

  * **Rule-based detection** (using pattern rules).
  * **Machine learning–based detection** (using NLP and anomaly models).
* Developed **two tools** implementing these approaches.
* Conducted **initial evaluation** on **246 Kaggle datasets**, showing:

  * Data smells occur frequently but in **manageable quantities**.

---

### **Applications & Future Work**

* **Proposed scenarios** for applying data smell detection across AI system lifecycles.
* Future research directions include:

  * Identifying which **data smells are most influential** to AI performance.
  * Using frameworks like **JENGA** (Schelter et al.) to quantify impact of data issues on ML models.
  * Exploring **data smell detection as a testing mechanism** to uncover subtle implementation bugs.
  * Developing **domain-specific data smell catalogues** (e.g., finance, industry, healthcare).
  * Building upon existing research such as **Ehrlinger et al.** on patterns of missing industrial data.

---

**In summary:**
The study establishes *data smells* as a new conceptual and practical lens for understanding and mitigating latent data quality issues in AI systems—bridging theory, tooling, and real-world validation to pave the way for further research and domain adaptation.


