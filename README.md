# A product quality model for cloud services

# Welcome {#inicio}
This site provides supplementary material for the article **_A product quality model for cloud services_** by Ximena Guerrón<sup>1,2</sup>, Silvia Abrahão<sup>2</sup>, Marta Fernández-Diego<sup>2</sup> and Emilio Insfran<sup>2</sup>.

<sup>1</sup> Facultad de Ingeniería y Ciencias Aplicadas, Universidad Central del Ecuador, Quito, Ecuador.<br>
<sup>2</sup> Instituto Universitario Mixto de Tecnología Informática, Universitat Politècnica de València, Valencia, Spain.

The article proposes a **platform-independent product quality model for cloud services** that links the high-level quality characteristics of ISO/IEC 25010 to measurable, cloud-specific quality attributes, metrics and operationalizations. It also proposes a **quality assessment approach** for deriving customized quality models and applying them to a specific cloud service. An **exploratory participatory case study** in an IT company shows how the approach was applied to a real SaaS product.

This site contains the elements that, owing to their size, could not be included in the article: the complete hierarchical decomposition of the quality model, its interactive implementation, and the high-resolution figures of the case study. The reader is referred to the article for the definitions, the research method and the discussion of results.

### The model at a glance

| Element | Count |
|---|---|
| Quality characteristics | **9** (8 from ISO/IEC 25010 + 1 new: *Non-technical*) |
| Sub-characteristics | **78** (24 from ISO/IEC 25010 + 54 cloud-specific) |
| Quality attributes | **226** |
| Metrics | **399** |
| Operationalizations | **455** |

## Index

**A. Quality model for cloud services**
1. [Quality model metamodel](#metamodel)
2. [Method](#method)
3. [Building the quality model](#building)
4. [Quality model for cloud services](#model)
5. [Interactive Power BI implementation](#powerbi)

**B. Case study**

[How to cite](#cite)

## A. Quality model metamodel {#metamodel}
The quality model uses the ISO/IEC 25010 standard as a baseline. It decomposes the standard's characteristics into sub-characteristics adjusted to the cloud service domain, and these into objectively measurable attributes that are measured with specific metrics. 

<a href ="./images/modelo.png"> Figure 1 </a> shows the metamodel that describes the concepts of the quality model and how they relate to cloud domain concepts.

![Metamodel](./images/modelo.png "Figure 1")

 Figure 1. <a href ="./images/modelo.png"> Metamodel of the quality model </a> (Guerron et al. 2020) <br>
  <br> 

Main concepts of the metamodel:
- **Characteristics** are non-measurable aspects that are used in the quality model to categorize a high-level aspect that can be evaluated.
- **Subcharacteristics** specify the aspects to be evaluated but are not objectively measurable and are broken down into quality attributes. These are contained in the characteristic metaclass with the relationship to itself.
- **Attributes** are objectively measurable quality aspects (i.e., physical, abstract) that are not further decomposed and can be measured using metrics.
- **Metrics** define a possible way to measure an attribute. It provides a measurement scale (i.e., nominal, ordinal, interval, ratio, or absolute) combined with a measurement approach (i.e., measurement method or measurement function).
- **Operationalization** is the core of the metamodel, which establishes a mapping between the generic definition of a metric and the artifact or cloud platform where the metric is measured. 



## 2. Method {#method}

The quality model was built with a **mixed approach** (Wagner et al. 2015) that combines two sources of knowledge (Figure 2):

- **Top-down:** the eight quality characteristics and 31 sub-characteristics of **ISO/IEC 25010**, which define quality at a high level of abstraction but must be adapted to the cloud domain (virtualization, elasticity, multi-tenancy, IaaS/PaaS/SaaS service models, and multiple stakeholder perspectives).
- **Bottom-up:** the **taxonomy of cloud service quality metrics** obtained in our previous systematic literature review (SLR) ([Guerron et al. 2020](https://doi.org/10.1109/ACCESS.2020.3009079)). The SLR screened 4,333 studies published between 2006 and 2018 and selected 84 primary studies, yielding **235 attributes, 406 metrics and 470 operationalizations**. Inter-rater agreement (Fleiss' Kappa) was 0.87 for study selection and 0.84–0.95 for the nine data extraction criteria.

Both inputs were integrated through **thematic analysis and semantic integration** (mapping, merging, duplicate removal, multi-stakeholder alignment and domain contextualization). The resulting model provides **bidirectional traceability**: top-down (characteristic → sub-characteristic → attribute → metric) and bottom-up (metric → attribute → sub-characteristic → characteristic).

<img src="./images/Figure2.png " alt="Figure 2" width="600px" align="center">


Figure 2. <a href ="./images/Figure2.pdf">Mixed approach for constructing the cloud service quality model </a> <br> 


## 3. Building quality model {#building}
The hierarchical decomposition was refined using thematic analysis (Braun and Clarke 2006; Cruzes and Dybå 2011), combining deductive categorization based on ISO/IEC 25010 with inductive refinement of the concepts in the metric taxonomy. Figure 3 shows the process, carried out collaboratively by the authors in working sessions.

<img src="./images/Figure3.png" alt="Figure 3" width="700px" align="center">

Figure 3. <a href="./images/Figure3.pdf">Process for the hierarchical refinement of the cloud service quality metric taxonomy</a> <br>

1. **Recoding taxonomy elements.** The taxonomy elements were recoded (supported by Mendeley and Excel) through four operations:
   - *Cleaning and exclusion:* 15 metrics referring to formal-model elements or non-QoS metrics were removed (e.g., TGuard, reset state, StreamEye).
   - *Renaming and normalization:* 208 metrics were reassigned to renamed or normalized attributes (e.g., *Learnability* → *Learnability effort*).
   - *Merging and splitting:* 25 attribute codes were merged and 20 were split (e.g., *Integrity* → *Data integrity* and *Service integrity*).
   - *Addition of new codes:* 68 attributes were introduced to improve clarity (e.g., *Workload and queuing*, *Provisioning precision*).
2. **Transforming codes into themes.** Codes were compared and grouped iteratively into themes for each characteristic, sub-characteristic, attribute and metric. For example, the *Time behavior* theme aggregated 57 codes, consolidated into 44 attributes. This step identified **78 sub-characteristics**: 24 from ISO/IEC 25010 and 54 that emerged from the taxonomy (e.g., *Scalability*, *Elasticity*), defined by architectural layer (e.g., *Physical utilization*, *Networking capacity*) or by the distinction between services and resources (e.g., *Service availability*, *Resource recoverability*).
3. **Reviewing and refining themes.** Themes were checked for overlaps, redundancies and inconsistencies (synonyms and homonyms, definitions, measurement methods and functions, units, and measured artifacts). Codes were split (e.g., *Physical capacity* into two sub-characteristics and four attributes), reassigned (e.g., *Internet accessibility* moved from Performance efficiency to Reliability), and the structure was refined (e.g., *Scalability* separated from *Elasticity*, *Modularity* from *Modifiability*).

Finally, an **external academic expert in software quality** reviewed the conceptual structure and semantic consistency of the model. As a result, a new characteristic, **Non-technical**, was introduced to group metrics that could not be allocated to any ISO/IEC 25010 characteristic: economic aspects (e.g., cost), contractual and regulatory aspects (e.g., SLA satisfaction, security certification, compliance), and deployment and delivery context (e.g., data center location, self-provisioning).

Figure 4 shows how the resulting attributes, metrics and operationalizations are distributed across the quality characteristics.

<img src="./images/Figure2-1.png" alt="Figure 4" width="700px" align="center">

Figure 4. <a href="./images/Figure2-1.png">Quality attributes, metrics and operationalizations per characteristic (inner, middle and outer rings)</a> <br>

<br>

## 4. Quality model for cloud services {#model}
The model is organized hierarchically, from characteristics and sub-characteristics to attributes, metrics and operationalizations. It is **platform-independent**: it can be customized for different cloud platforms, service models (IaaS, PaaS, SaaS) and stakeholders (providers, consumers, brokers, developers and end users).

Figure 5 shows the model down to the level of sub-characteristics, distinguishing the elements taken from ISO/IEC 25010 from those added in this work. The numbers in brackets are **[attributes, metrics, operationalizations]**.

![Figure 5](./images/Figure4.png "Figure 5")

Figure 5. <a href="./images/Figure4.pdf">Cloud service quality model: characteristics and sub-characteristics</a> <br>

| # | Characteristic | Attributes | Metrics | Operationalizations |
|---|---|---|---|---|
| 1 | Performance efficiency | 118 (52.2%) | 234 | 270 |
| 2 | Reliability | 40 (17.7%) | 70 | 84 |
| 3 | Security | 16 (7.1%) | 20 | 20 |
| 4 | Maintainability | 11 (4.9%) | 19 | 20 |
| 5 | Portability | 9 (4.0%) | 10 | 10 |
| 6 | Functional suitability | 7 (3.1%) | 14 | 19 |
| 7 | Usability | 8 (3.5%) | 9 | 10 |
| 8 | Compatibility | 4 (1.8%) | 4 | 4 |
| 9 | Non-technical *(new)* | 13 (5.8%) | 17 | 18 |

## 5. Interactive Power BI implementation {#powerbi}

The full quality model (characteristics, sub-characteristics, attributes, metrics and operationalizations) is implemented in **Power BI**. The underlying data schema consists of interrelated tables whose primary and foreign keys keep every entity of the model consistent and traceable. The dashboard lets you navigate from abstract characteristics down to metrics, explore the model interactively, and add your own metrics or create views for a specific evaluation scenario.

### Instrucctions to **PowerBI Quality Model for Cloud Services** <br> 

 1. Download **PowerBI file** on Local
 <a href ="./files/modelv3.pbix"> Quality Model for Cloud Services </a> <br> 
 2. Open <a href = "https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads"> Power BI application on cloud </a> <br> 
 3. In the Power BI service, open **My wokspace**.
 4. Choose **Import** → **Report, Paginated Report or Workbook**.
 5. Seleect **From this computer** search the local file.


 For more details, watch the **Demo Video**

 <video width="640" height="360" controls>
  <source src="./files/demo.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

<!--[Watch the video]<a href = "https://github.com/ximeguerron/qualityModel/files/demo.mp4" target="_blank">**Demo **</a><br/>Download and play the Demo PowerBI Project

Link to **Excel** file <a href ="https://support.office.com/en-us/article/Start-the-Power-Pivot-add-in-for-Excel-a891a66d-36e3-43fc-81e8-fc4798f39ea8"> How to enable Excel complements

NOTE: In order to visualize the reports, please enable de _Power Pivot_ and _Power View_ complements of Excel. -->


# B. Case study
This section provides the high-resolution figures of the exploratory case study reported in Section 6 of the article, in which the quality model was customized and applied to Social Alert (SAlert), a SaaS data science system, monitored across the IaaS, PaaS and SaaS layers with New Relic.

Figure 6 shows the customized quality model for the SAlert cloud service evaluation. Numbers indicate the metrics associated with each attribute. 

![Figure 6](./images/Figure6.png "Figure 6")
 Figure 6.<a href ="./images/Figure6.pdf">SaaS Salert Quality Model</a> <br> 

We used a third-party tool called New Relic to perform the measurements by gathering low-level raw data from the components of the SaaS, calculating others’ metrics, and resulting in values on the measurement scales.
We present the graphical representation of some measurement results performed during a period of time for some specific metrics, and we separate them into different dashboard groupings by layers of component monitoring (e.g., host, PostgreSQL, containers, API).

<a href ="./images/Figure9.pdf"> Figure 7 </a> reports the monitored SaaS API using the throughput, response time, success, and error rate measurements.

![Figure 7](./images/Figure9.png "SaaS monitor")
 Figure 7.<a href ="./images/Figure9.pdf">SaaS monitor </a> <be> 

<a href ="./images/Figure8.a.pdf"> Figure 8.a </a>, reports the PaaS PostgreSQL instance's current state we monitored the connections, commits, and the DB operations rate as new metrics. 

Regarding the  <a href ="./images/Figure8.b.pdf"> Figure 8.b </a> PaaS containers, we represented the memory usage, and packets received and sent. Resources are shared
among all the containers.

![Figure 8.a](./images/Figure8.a.png "Figure8.a")
 Figure 8.a.<a href ="./images/Figure8.a.pdf">PaaS DB Instance monitor</a> <br> 

![Figure 8.b](./images/Figure8.b.png "PaaS Container monitor")
 Figure 8.b.<a href ="./images/Figure8.b.pdf">PaaS Container monitor</a> <be> 


<a href ="./images/Figure7.pdf"> Figure 9 </a>, reports the current IaaS state with the usage of CPU, memory, and storage measurements.

![Figure 9](./images/Figure7.png "IaaS monitor")
  Figure 9.<a href ="./images/Figure7.pdf">IaaS monitor </a> <br> 

  
<!--The tool monitor setting and   <p> 1. <a href ="https://onenr.io/02wdKxE1XQE"> IaaS monitor </a> <br>-->
  
# How to cite {#cite}

> Guerrón, X., Abrahão, S., Fernández-Diego, M., Insfran, E. *A product quality model for cloud services.*

<!-- TODO: add journal, volume, pages and DOI once the article is published. -->

## Related work by the authors {#related}

> Guerrón, X., Abrahão, S., Insfran, E., Fernández-Diego, M., González-Ladrón-De-Guevara, F. *A taxonomy of quality metrics for cloud services.* IEEE Access 8, 131461–131498 (2020). [https://doi.org/10.1109/ACCESS.2020.3009079](https://doi.org/10.1109/ACCESS.2020.3009079)

<a href="./images/taxonomy.png">Taxonomy of QoS metrics for cloud services</a> (from the 2020 study, used as the bottom-up input to the quality model).

## Acknowledgements {#acknowledgements}

This research has been funded by the CALIPRO project (CIAICO/2024/323) of the Generalitat Valenciana (GVA) and by the Universitat Politècnica de València (UPV) under the program "Ayuda a Primeros Proyectos de Investigación" (PAID-06-24), Spain. The work of Ximena Guerrón has been funded by the Universidad Central del Ecuador.

## Support or Contact 

Have trouble with Pages or any questions or suggestions? Please contact us by email 
