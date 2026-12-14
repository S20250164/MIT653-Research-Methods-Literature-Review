# Week 5 – Draft Literature Review

## Research Topic

IoT and Smart Healthcare: How Artificial Intelligence Can Be Used in Smart Healthcare Systems

## Research Question

How does AI in a smart healthcare system decrease diagnosis time and improve the accuracy of disease diagnosis when compared to the conventional methods in health care?

## Abstract

This literature review examines how artificial intelligence (AI) and the Internet of Things (IoT) can support smart healthcare, with particular attention to diagnostic accuracy and diagnosis time. Nine core studies, including reviews, experimental frameworks and wearable clinical validation, are synthesised. The literature indicates that connected sensors and machine learning can support continuous monitoring, health classification and early identification of abnormalities. Cloud and edge computing can facilitate timely analysis, while privacy-preserving and explainable AI approaches address some implementation concerns. However, differences in prediction tasks, small datasets and limited clinical validation restrict comparisons with conventional healthcare. Faster computational processing should not be equated with shorter clinical diagnosis time. Interoperability, algorithmic fairness and real-world evaluation are identified as priorities for future research according to the review. In conclusion, AI-powered IoT systems provide potential clinical decision support, but their performance and safety need to be further evaluated.

## 1. Introduction and Background

With the arrival of the Internet of Things and Artificial Intelligence, healthcare as we know it is at the start of change. Today, healthcare systems typically involve patients going to a medical facility, such as a clinic or hospital, where they have their medical symptoms evaluated, tests performed and diagnoses made. Although this process works well, it could lead to potentially unnecessary time delays in patients' receiving the healthcare they require-particularly if the patient requires continuous monitoring, or if the healthcare system has limited resources available to manage the care of a large patient population.

The Internet of Things (IoT) is a system of interconnected devices that exchange and share data through the internet. In healthcare, such devices can include blood glucose or blood pressure monitors, heart rate sensors, temperature sensors, and other smart healthcare equipment and wearable technology. All these devices collect patient information that can be relayed to a medical care system.

With Artificial Intelligence, computers can analyse data at scale to spot patterns, enabling medical professionals to make more informed decisions. Using data captured from IoT-enabled devices, AI-driven data analysis can enable the tracking of patient health status over time, evaluate for signs of health problems, and detect early signs of health changes.

Healthcare systems can become smarter with the help of integration of AI and IoT technologies. Smart health can be used in many ways, including providing patients with more effective monitoring at home, bringing personalised care, and helping to make better decisions at the point of care. However, for these technologies to be beneficial in clinical environments, they must be implemented with careful consideration of patient privacy and cybersecurity concerns, along with appropriate data and algorithm considerations.

This study investigates the smart healthcare field, the usage of these technologies and the impact that Artificial Intelligence can have on improving disease diagnosis accuracy, in comparison with the conventional methods of diagnosis.

## 2. Purpose and Aims of the Literature Review

This literature review looks at AI in IoT applications in smart healthcare. The IoT consists of internet-connected devices and the data collected from them. When IoT devices are connected and combined with AI, these technologies help to support healthcare professionals by analysing patients’ medical information, clinical decision-making and monitoring.

The review examines AI–IoT integration, wearable data collection, machine learning applications, clinical decision support, and limitations involving diagnostic accuracy, diagnosis time, privacy and security.



## 3. Literature Review Process

A systematic literature review was performed to discover related academic research in the field of integrating Artificial Intelligence (AI) and the Internet of Things (IoT) with smart healthcare systems. Articles from research were gathered from the academic databases like Google Scholar, IEEE Xplore, ScienceDirect, PubMed and SpringerLink. The search terms used were: “AI in smart healthcare,” “IoT in healthcare,” “disease diagnosis accuracy,” “diagnosis time” and “remote patient monitoring.”

Peer-reviewed studies published between 2021 and 2026 and directly relevant to the research question were selected. Publications that were duplicate, non-academic or unrelated to the study were eliminated. The nine core research papers were chosen; these consisted of systematic reviews, surveys, experimental studies and clinical validation studies. Research objectives, methodology, key findings, strengths and limitations were used to evaluate each paper. Based on the selected studies, a concept matrix and literature map were generated to compare the selected studies, research gaps, and future research opportunities were identified and developed..

## 4. Literature Review Findings

### 4.1 IoT in Smart Healthcare Systems

Physiological data like blood pressure, temperature, heart rate and physical activity are gathered by connected medical devices. Aversano et al. \[1\] describe how AI can analyze wearable sensor data to help with monitoring and prediction, and address reliability of algorithms and patient privacy. Guo et al. \[2\] created a convolutional neural network (CNN) based cloud-IoT system for health state classification of healthy, sub-healthy and ill. This system was not disease specific and had an average classification accuracy of 77.61% over 6 volunteers.

Alshamrani \[3\] illustrates how remote monitoring can help achieve access to healthcare by enabling healthcare providers to monitor patients in-between appointments. Security, scalability and interoperability were listed as challenges to wider implementation by the survey. These studies together indicate the role IoT plays as the infrastructure for data collection in intelligent healthcare, and AI as the platform to turn measures into information. But, there is no clinical diagnosis that can be established by continuous monitoring alone.

![Cloud-IoT healthcare architecture](HealthcareArchitecture.jpeg)



Figure 1. Cloud-IoT and deep learning health monitoring architecture. Source: Guo et al. \[2\].

### 4.2 Artificial Intelligence in Smart Healthcare

Artificial Intelligence is the fundamental analysis engine of current smart healthcare ecosystems, turning massive streams of physiological and clinical information into actionable clinical knowledge \[4\], \[5\]. While traditional medicine makes use of periodic episodic assessments at the point of care, AI-powered tools consume and analyze heterogeneous information flows from wearables, EHRs, and bedside medical monitoring devices \[4\], \[6\]. Various supervised ML methods, such as SVM, Random Forest, and Gradient Boosting, are extensively used to classify structured clinical variables to stratify patients' risks and perform fall detection and physiological abnormalities screening \[7\], \[8\], \[9\]. At the same time, DL methods, including CNN and LSTM networks, learn multi-scale spatial and temporal features from time-series waves, such as ECGs, PPG, and medical imaging \[10\], \[11\]. By transitioning healthcare practice from reactive care to proactive personalized medicine, AI improves clinical decision support systems, optimizes the use of healthcare resources in hospitals and brings continuous specialist-level monitoring to outpatient and home settings \[5\], \[6\], \[9\], Topol \[12\] also describes AI as a tool for supporting clinicians and improving workflows rather than replacing clinical judgement.

### 4.3 AI in Improving Disease Diagnosis Accuracy

Increased diagnostic accuracy is among the major clinical benefits of AI in smart healthcare \[4\], \[10\]. Physiological data collected continuously in ambulatory settings often include latent non-linear biomarkers, which can be hard to identify via manual inspection or static clinical thresholds \[10\], \[7\]. The problem is solved with deep neural network training on noisy input signal streams in order to learn hierarchical representations of features \[10\], \[11\]. As an example, Poh et al. \[10\] successfully tested a deep learning algorithm for continuous AF diagnosis using wrist-worn wearable device in ambulatory patients with sensitivity, specificity, and AF burden quantification matching that of gold standard patch monitors. Likewise, Damera et al. \[5\] showed significantly superior results of ML and DL models used for cloud analysis of multi-parameter IoMT telemetry compared to rule-based baseline algorithms in early anomaly detection. Feature selection and outlier filtering neural network hybrid optimizations also diminish the problem of motion artifacts and decrease the number of false-positive alerts \[4\], \[7\]. In applications involving chronic cardiorespiratory and metabolic diseases, AI-powered pattern recognition increases diagnostic sensitivity at early stage and enhances reliability of clinical decision-making \[5\], \[8\], \[11\]. A systematic review by Liu et al. \[13\] compared deep learning with healthcare professionals in medical imaging; its findings provide context but cannot be directly generalised to wearable IoT systems..

### 4.4 AI in Reducing Diagnosis Time

In addition to enhancing classification accuracy, AI may shorten the time needed between the onset of physiological anomalies and their clinical treatment \[4\], \[5\]. In conventional diagnostic workflows, there is often a problem associated with late patient presentation, overcrowding in the emergency room, and subsequent delays at the laboratory or specialist referral stages \[6\], \[11\]. AI-driven inference engines can alleviate these problems as they allow the continuous screening of physiological signals and risk classification once the patient's physiological data becomes available \[4\], \[10\]. An optimized AI diagnostic solution tailored specifically to telemedicine has been proposed by Naik et al. \[4\] that allows signal preprocessing and disease diagnosis almost in real-time by remote physicians. Simultaneously, Damera et al. \[5\] found out that the integration of cloud-based analytics and continuous ingestion of IoMT data may support faster alerts for remote patients. Moreover, running lightweight or quantized neural networks on edge gateways ensures immediate local inference on physiological data in milliseconds \[10\], \[11\], \[14\]. Therefore, AI-powered clinical triage prioritizes cases that require immediate attention, may reduce diagnostic delays, and facilitates the clinical treatment of patients \[4\], \[5\], \[9\].

### 4.5 Integration of AI and IoT in Smart Healthcare

Combination of AI and IoT, referred to as the Artificial Intelligence of Medical Things (AIoMT), represents a closed-loop framework that interlinks physical sensing with fast networking and intelligent clinical analytics \[4\], \[5\], \[14\]. In this hierarchical process chain, wearable and implanted biosensor-based IoT devices continually capture patients’ vital signals (heart rate, SpO2, blood pressure, ECG/PPG waves) and relay the information using efficient wireless protocols and 5G/6G gateways \[4\], \[6\], \[11\]. Edge computing nodes carry out preliminary noise removal, data reduction, and timely local inference tasks, whereas the cloud carries out high computation model learning, long-term EHR integration, and population-scale analysis \[5\], \[14\], \[2\]. The complementary integration of both systems solves the shortcomings of each approach individually: IoT provides pervasive monitoring of the patient’s state, while AI converts the huge and heterogeneous flows of sensor data into meaningful medical insights \[4\], \[5\], \[8\].

### 4.6 Concept Matrix

Table 1 compares the nine core studies by method, application, evidence and limitations. The findings are not directly comparable because the studies evaluate different tasks.

| Authors and years | AI techniques | Application | Evidence | Limitation |
| --- | --- | --- | --- | --- |
| Baker and Wei (2023) | AIoT and machine learning | Smart healthcare architecture | AI and IoT integration opportunities | Privacy and reliability |
| Otapo et al. (2025) | Machine learning, deep learning and federated learning | IoMT-based disease prediction | Early disease prediction and detection | Small sample |
| Singar et al. (2026) | Machine learning and deep learning | Remote patient monitoring | 101 research studies reviewed | Lack of standardised evaluation |
| Naik et al. (2026) | CNN-GRU, federated learning and explainable AI | Real-time monitoring and telemedicine | 96.3% accuracy and 28% lower processing latency | Limited real-world clinical testing |
| Damera et al. (2025) | Transformer-based deep learning | Cloud-based IoMT patient monitoring | 98.62% model accuracy | Limited dataset of 299 patient records |
| Aversano et al. (2024) | Machine learning and deep learning | Smart wearable healthcare devices | Supports health monitoring and prediction | Patient privacy and algorithm reliability |
| Guo et al. (2021) | Convolution neural network | Cloud-IoT health monitoring | 77.61% health classification accuracy | Small sample of six volunteers |
| Alshamrani (2022) | Machine learning and AI | Remote healthcare monitoring | Improved healthcare accessibility and personalised care potential | Scalability, security and interoperability |
| Poh et al. (2023) | Deep learning |  | Deep learning |
|  | Deep learning |</td>
<td>Wearable atrial fibrillation detection</td>
<td>96.1% sensitivity; 98.1% specificity (interval)</td>
<td>Lower patient-level specificity</td>
</tr>
</tbody>
</table>

### 4.7 Literature Map

The nine studies are grouped into four related themes, showing how sensing, intelligent analysis and infrastructure contribute to clinical decision support.

![Literature map](LiteratureMap.png)



> Figure 2: Literature map

### 4.8 Critical Analysis: Strengths and Weaknesses

The literature reviewed confirms that the combination of Artificial Intelligence (AI) and the Internet of Things (IoT) can greatly enhance healthcare monitoring, health evaluation and clinical decision-making. In order to achieve a high classification accuracy of 77.61% for health status, Guo et al. \[2\] proposed a wearable sensor-based smart healthcare system, which integrated the cloud computing and deep learning approaches. In a similar way, Damera et al. \[5\] reported an accuracy of 98.62% with a Transformer-based model. By leveraging AI, Naik et al. \[4\] reported an accuracy of 96.3% while also cutting down the processing time by about 28%, which shows the capability of AI to aid in quicker data analysis for healthcare systems. Moreover, Poh et al. \[10\] also supported their argument with clinical evidence, and they found that the measurement-interval level achieved 96.1% sensitivity and 98.1% specificity for wearable cardiac monitoring. Continuous monitoring and the enhancement of health services are also identified as potential advantages of the reviews done by Singar et al. \[15\] and Alshamrani \[3\].

While these are some of its advantages, a number of disadvantages exist. Due to limited sample size of the volunteers used in the study and a small number of patient records (299) used by Damera et al. \[5\] to create their dataset, the results of their study may not be easily generalisable. Furthermore, direct comparison of performance is challenging due to variations in datasets and algorithms and prediction tasks. Naik et al. \[4\] showed that the data processing was faster, but this doesn't necessarily mean that the clinical diagnosis time was shorter. Similarly, when individual patients were used to evaluate specificity, Poh et al. \[10\] reported much lower specificity. Aversano et al. \[1\] and Otapo et al. \[16\] found other issues on data security, interoperability and practical implementation, while Baker and Wei \[14\] found other issues on data security and practical implementation. In general, the literature shows encouraging technological advances that require increased clinical evidence if they are put into practice in healthcare. Kelly et al. \[17\] emphasis that clinical impact requires validation and integration into actual healthcare workflows.

### 4.9 Emerging Trends, Patterns and Research Implications

The transition from traditional healthcare to predictive, personalised and remotely accessible healthcare services is one of the major trends identified in the literature. Alshamrani \[3\] and Singar et al. \[15\] emphasize the increasing significance of wearable devices and remote patient monitoring, enabling health care workers to monitor patients in non-hospital settings. Other recent developments involve the use of sophisticated deep learning models like convolutional neural networks (CNN) and Transformer-based models for detecting health irregularities \[2\], \[5\], \[10\]. Other key advancements in smart healthcare are edge computing, federated learning, and explainable AI. Naik et al. \[4\] show how these technologies can be applied in terms of faster data processing, protection of privacy and transparency of models. The importance of privacy-preserving learning techniques in disease prediction is also mentioned by Otapo et al. \[16\]. These advances have potential to enhance access to healthcare, timely medical intervention and avoid unindicated or unnecessary hospital visits. However, their use in practice will need to be studied in clinical trials. Rieke et al. \[18\] describe federated learning as a way to collaborate across institutions without pooling raw patient data. However, explainability alone does not establish clinical reliability, as Ghassemi et al. \[19\] argue.

### 4.10 Challenges, Limitations and Ethical Considerations

While AI and IoT have tremendous potential to benefit healthcare, there are some technical and ethical considerations to consider when implementing these solutions. Patient data privacy is one of the main concerns, since connected medical devices are constantly gathering and transmitting health related data. Aversano et al. \[1\] and Baker and Wei \[12\] present some security and privacy issues that could influence the reliability of smart healthcare systems. Technical issues involve data quality, dependency on the network, interoperability and scalability of devices \[15\], \[3\]. Moreover, small and non-representative datasets can lead to algorithmic bias and yield inaccurate predictions for other populations of patients. Poh et al. \[10\] showed that the differences in detection performance among the participant groups highlight the need for diverse clinical evaluation. Ethical issues include informed consent by patients, transparency and accountability for wrongful AI-driven suggestions. While federated learning and explainable AI present opportunities \[4\] \[16\] health professionals should continue to exercise reasonable control over the safety of patients and responsible decision making. Obermeyer et al. \[20\] demonstrate that inappropriate prediction targets can introduce inequities even when an algorithm appears accurate.

### 4.11 Research Gaps and Future Research

The analysed literature points out that there are several research gaps that need to be filled before the implementation of AI-based smart healthcare systems becomes widespread. One of the major gaps is the lack of clinical testing of the proposed AI models. Smaller datasets and less diversity are used in the studies by Guo et al. \[2\] and Damera et al. \[5\] and larger and more diverse datasets are needed. It is recommended to explore AI models in different hospitals and patient groups in the future. Standardisation of performance evaluation and interoperability of healthcare technologies is another key critical gap \[15\], \[12\]. A set of common evaluation frameworks and establishing communication standards for researchers should be developed to enhance compatibility and reliability of systems. In addition, future research should explore the possibility of meaningful reduction in clinical diagnosis time with faster computational process \[4\]. Greater focus is also needed on privacy preserving AI, algorithmic fairness, explainability and long-term patient monitoring \[1\], \[16\], \[10\]. These enhancements may help in the implementation of safer and more effective healthcare.

## 5. Conclusions

The literature review shows that the combination of AI and IoT can significantly impact the healthcare industry, enabling real-time monitoring, early disease detection, and intelligent clinical decisions. The reviewed studies demonstrate the potential of machine learning and deep learning algorithms to improve health classification and early detection of abnormality. However, increased data processing doesn't imply reduced clinical diagnosis time. Patient privacy and data security, algorithmic bias, interoperability and limited clinical validation are all challenges. Further research needs to focus on larger datasets, clinical testing in real-world settings, and the development of robust, transparent AI systems to guarantee that smart healthcare systems are dependable, accessible and advantageous for both patients and healthcare professionals.

## References

\[1\] L. Aversano, M. Iammarino, I. Mancino, and D. Montano, "A systematic review on artificial intelligence approaches for smart health devices," PeerJ Computer Science, vol. 10, Art. no. e2232, 2024, doi: 10.7717/peerj-cs.2232.

\[2\] B. Guo, Y. Ma, J. Yang, and Z. Wang, "Smart healthcare system based on cloud-Internet of Things and deep learning," Journal of Healthcare Engineering, vol. 2021, Art. no. 4109102, 2021, doi: 10.1155/2021/4109102.

\[3\] M. Alshamrani, "IoT and artificial intelligence implementations for remote healthcare monitoring systems: A survey," Journal of King Saud University – Computer and Information Sciences, vol. 34, no. 8, pp. 4687–4701, Sep. 2022, doi: 10.1016/j.jksuci.2021.06.005.

\[4\] N. Naik, N. Kassetty, S. Chippagiri, P. Randhawa, B. M. Z. Hameed, and V. Patil, "Design and optimisation of an IoT-based artificial intelligence framework for real-time health monitoring and telemedicine diagnostics in smart healthcare systems," Discover Internet of Things, vol. 6, Art. no. 37, 2026, doi: 10.1007/s43926-026-00306-w.

\[5\] V. K. Damera, R. Cheripelli, N. Putta, G. Sirisha, and D. Kalavala, "Enhancing remote patient monitoring with AI-driven IoMT and cloud computing technologies," Scientific Reports, vol. 15, Art. no. 24088, 2025, doi: 10.1038/s41598-025-09727-z.

\[6\] A. Goel and S. Neduncheliyan, "Health monitoring and diagnostic platform based on AI and IoMT sensors: An overview of methodologies and challenges," in Proc. 1st Int. Conf. Trends Eng. Syst. Technol. (ICTEST), 2024, pp. 1–5, doi: 10.1109/ICTEST60614.2024.10576159.

\[7\] P. P. Swami, "An AI–IoT integrated framework for disease diagnosis in smart healthcare systems," Scientific Culture, vol. 12, no. 4, pp. 9773–9780, 2026, doi: 10.5281/zenodo.12426956.

\[8\] M. F. Khan et al., "An IoMT-enabled smart healthcare model to monitor elderly people using machine learning technique," Computational Intelligence and Neuroscience, vol. 2021, Art. no. 2487759, 2021.

\[9\] M. E. Karar, H. I. Shehata, and O. Reyad, "A survey of IoT-based fall detection for aiding elderly care: Sensors, methods, challenges and future trends," Applied Sciences, vol. 12, no. 7, Art. no. 3276, 2022.

\[10\] M.-Z. Poh et al., "Validation of a deep learning algorithm for continuous, real-time detection of atrial fibrillation using a wrist-worn device in an ambulatory environment," Journal of the American Heart Association, vol. 12, no. 19, Art. no. e030543, Oct. 2023, doi: 10.1161/JAHA.123.030543.

\[11\] Q. U. A. R. Asif, "AI-driven smart healthcare: A comprehensive survey of data collection, IoT-enabled sensing, 5G/6G communications and deep learning for early diagnosis," International Journal of Computer Applications, vol. 187, no. 39, Sep. 2025.

\[12\] E. J. Topol, “High-performance medicine: the convergence of human and artificial intelligence,” Nature Medicine, vol. 25, pp. 44–56, 2019, doi: 10.1038/s41591-018-0300-7.

\[13\] X. Liu et al., “A comparison of deep learning performance against health-care professionals in detecting diseases from medical imaging: a systematic review and meta-analysis,” The Lancet Digital Health, vol. 1, no. 6, pp. e271–e297, 2019, doi: 10.1016/S2589-7500(19)30123-2.

\[14\] S. Baker and W. Xiang, "Artificial intelligence of things for smarter healthcare: A survey of advancements, challenges, and opportunities," IEEE Communications Surveys & Tutorials, vol. 25, no. 2, pp. 1261–1293, 2nd Quart., 2023, doi: 10.1109/COMST.2023.3256323.

\[15\] S. Singar, R. S. Dhaka, and M. Sharma, "A review of machine learning and the Internet of Things for remote patient monitoring covering advances, challenges, and opportunities," Discover Computing, vol. 29, Art. no. 768, 2026, doi: 10.1007/s10791-026-10564-5.

\[16\] A. T. Otapo, A. Othmani, G. Khodandelou, and Z. Ming, "Prediction and detection of terminal diseases using Internet of Medical Things: A review," Computers in Biology and Medicine, vol. 188, Art. no. 109835, 2025.

\[17\] C. J. Kelly, A. Karthikesalingam, M. Suleyman, G. Corrado, and D. King, “Key challenges for delivering clinical impact with artificial intelligence,” BMC Medicine, vol. 17, Art. no. 195, 2019, doi: 10.1186/s12916-019-1426-2.

\[18\] N. Rieke et al., “The future of digital health with federated learning,” npj Digital Medicine, vol. 3, Art. no. 119, 2020, doi: 10.1038/s41746-020-00323-1.

\[19\] M. Ghassemi, L. Oakden-Rayner, and A. L. Beam, “The false hope of current approaches to explainable artificial intelligence in health care,” The Lancet Digital Health, vol. 3, no. 11, pp. e745–e750, 2021, doi: 10.1016/S2589-7500(21)00208-9.

\[20\] Z. Obermeyer, B. Powers, C. Vogeli, and S. Mullainathan, “Dissecting racial bias in an algorithm used to manage the health of populations,” Science, vol. 366, no. 6464, pp. 447–453, 2019, doi: 10.1126/science.aax2342.

## AI Use Acknowledgement

AI assistance was used to consolidate the three member drafts, edit wording, organise the report, synthesise the abstract and standardise citations and tables. Group members should confirm and supplement this statement to reflect their actual use and retain the interaction records.
