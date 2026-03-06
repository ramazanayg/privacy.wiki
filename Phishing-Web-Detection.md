# **How Web Scraping and Machine Learning Are Transforming Phishing Detection**

Phishing continues to be one of the most pervasive and costly cyberattacks on the internet. Despite the rise of advanced security tools, attackers are getting better at crafting deceptive websites that mimic legitimate ones so convincingly that even experienced users fall for them. According to the study behind this blog, phishing remains a multi‑million‑dollar threat, with adversaries evolving rapidly to bypass URL heuristics, content filters, and even visual detection systems. 

Our research introduces an innovative approach: **using web scraping to build hybrid feature sets** that feed machine learning models for highly accurate phishing webpage detection. This hybrid approach significantly boosts detection performance across multiple public datasets, outperforming well‑known traditional and state‑of‑the‑art techniques. 

Let’s break down what makes this work stand out—and why it matters.

***

## **Why Phishing Detection Is Still So Hard**

Attackers today don’t just copy a logo or reuse suspicious URLs. They:

*   Reproduce entire page layouts
*   Clone client-side scripts
*   Use convincing domain names
*   Employ URL shorteners to conceal their tracks
*   Hijack user expectations through social engineering

Traditional approaches each have weaknesses:

*   **URL‑based filters** struggle with legitimate long URLs or cleverly crafted malicious ones.
*   **Visual similarity techniques** can be fooled by reused HTML scripts or subtly altered layouts.
*   **Search-engine‑based and list‑based approaches** cannot flag zero‑day phishing pages that have not yet been indexed or blacklisted.
*   **Deep learning models** require heavy datasets, long training times, and complex tuning.

This is where hybrid, scraped features become powerful: they capture signals from *multiple layers* of a webpage rather than relying on any single detection cue. 

***

## **The Core Idea: Hybrid Features via Web Scraping**

The paper proposes using **automated web scraping** to gather a comprehensive set of features from each URL across five major categories:  


### **1. URL‑Based Features**

These include length, hostname size, number of special characters, digit‑to‑letter ratio, the presence of HTTPS, redirection behavior, and use of URL shorteners.

### **2. Network‑Layer Features**

Features such as IP address validity and port choices help identify suspicious hosting configurations.

### **3. Domain‑Based Features**

Domain age, registration length, WHOIS information, and legitimacy indicators (like copyright presence) often distinguish genuine websites from malicious throwaways.

### **4. Content‑Based Features**

This involves scraping the HTML/CSS for attributes like:

*   number of hyperlinks
*   pop‑up windows
*   iFrames
*   right-click restrictions
*   hidden mouse‑over redirects

### **5. Search‑Engine‑Based Features**

Alexa ranking and Google indexing provide strong signals for identifying zero‑day phishing attempts or long‑standing legitimate websites.

By combining all of these, the model captures both the structural and behavioral fingerprints of phishing sites.

***

## **How the System Works**

The framework follows a clear flow:  

1.  **URLs are fed into a custom web scraper** built using Python libraries like BeautifulSoup, Requests, and Whois.
2.  The scraper’s crawler component browses to each page and collects its HTML, CSS, and network metadata.
3.  A structured hybrid dataset is generated from the scraped features.
4.  Multiple machine learning models—including XGBoost, Random Forest, Logistic Regression, SVMs, Neural Networks, and Autoencoders—are trained and evaluated.
5.  Principal Component Analysis (PCA) is optionally applied to explore dimension reduction benefits.

The team used high‑performance computing resources to accelerate scraping and model training. citeturn3fetch\_browser\_content0

***

## **Datasets Used**

Three widely referenced datasets were used to test generalizability:  

*   **OpenPhish / PhishTank dataset** – Over 12,000 records from phishing and legitimate URLs.
*   **Kaggle phishing dataset** – More than 11,000 URLs with 87 predefined features.
*   **Phishpedia dataset** – Contains URLs, logos, and HTML content, commonly used for visual-similarity benchmarking.

The hybrid features were scraped and applied consistently across all datasets.

***

## **Model Performance: XGBoost Leads the Pack**

Across all three datasets, models trained on scraped hybrid features showed impressive results. The standout performer was **XGBoost**, achieving:

*   **≥98% accuracy on all datasets**
*   Precision and recall superior to highly regarded baselines such as CANTINA+, SenseInput, Knowing Thy Domain, and Phishpedia’s original model  

Other models—such as Multilayer Perceptrons and Random Forests—also performed competitively, reaching above 90% accuracy.

Key feature contributors included:

*   ratio of digits in URL
*   Alexa ranking
*   domain validation
*   URL length
*   use of shortening services  
    citeturn3fetch\_browser\_content0

PCA experiments revealed that reducing to just two principal components still maintained strong accuracy for several models, suggesting potential for lightweight real‑time deployment.

***

## **Handling Real‑World and Zero‑Day Phishing**

One of the strongest claims of the paper is that this hybrid scraping approach is capable of detecting **phishing in the wild**, without needing a repository of known URLs.  

Because the system extracts features directly from any URL at crawl time, it can flag previously unseen phishing pages—including **zero‑day** ones.

Search‑engine‑based features like Alexa ranking help distinguish between new legitimate sites and malicious “pop-up” phishing pages that appear and vanish within days.

In tests, **9 out of 10 zero‑day phishing pages** were correctly identified using hybrid features. 
***

## **Why This Research Matters**

Phishing detection must evolve just as quickly as attackers do. This paper demonstrates three crucial advancements:

1.  **Web scraping retrieves richer, cleaner features** than static datasets usually contain.
2.  **Hybrid features outperform specialized approaches**, making detection more reliable across diverse scenarios.
3.  **Machine learning models, especially XGBoost, thrive on feature diversity**, producing high precision and recall even on difficult datasets.

This suggests that future anti‑phishing systems may rely more heavily on dynamic web scraping pipelines rather than static URL‑based features or slow‑to‑update blacklists.

***

## **Looking Ahead**

The authors note several promising directions for future work:  
citeturn3fetch\_browser\_content0

*   Incorporating logo recognition and visual similarity models
*   Scaling scraping pipelines to handle much larger datasets
*   Exploring new feature combinations
*   Improving scraping speed and efficiency through optimization
*   Integrating the model into real‑time detection systems

Given the strong results already achieved, these enhancements could make hybrid web‑scraping‑based phishing detection a leading defense mechanism.

Based on our following publication:
M. Boyapati and R. Aygun, "Phishing Web Page Detection using Web Scraping," SoutheastCon 2023, Orlando, FL, USA, 2023, pp. 167-174, doi: 10.1109/SoutheastCon51012.2023.10115148. 

