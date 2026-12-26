# Awesome literature review tools

Tools that find, screen, read and write up research papers, with what each one scored when somebody tested it and who ran the test.

Most lists of these tools repeat what the vendor says. This one gives a measured result for each tool where we found one, links the study behind it, and says when nobody has tested the tool.

A [living review of 134 studies][rapid] shows what to expect. Automated search tools found a median of 17% of the relevant papers. Active learning halved the screening work at 95% recall. Large language models reached a median recall of 88% on abstracts and a median accuracy of 63% on data extraction.

## Contents

- [How to read the tables](#how-to-read-the-tables)
- [Hosted search assistants](#hosted-search-assistants)
- [General deep research agents](#general-deep-research-agents)
- [Open-source search and question answering](#open-source-search-and-question-answering)
- [Building a search strategy](#building-a-search-strategy)
- [Survey and related-work writers](#survey-and-related-work-writers)
- [Screening and removing duplicates](#screening-and-removing-duplicates)
- [Data extraction and risk of bias](#data-extraction-and-risk-of-bias)
- [Whole systematic reviews](#whole-systematic-reviews)
- [Citation chasing and checking](#citation-chasing-and-checking)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## How to read the tables

| Column | Meaning |
|---|---|
| Links | The product site, the code, or both. The licence is the one GitHub detects. "No licence" means GitHub finds no licence file, so ask before you reuse the code |
| Paper | The paper that introduces the tool |
| Evaluation | A few results, each linked to its source. A result with no link comes from the tool's own paper |
| Tested by | **Independent** means no author of the test built the tool. **Developers** means the makers ran it. **Both** means we cite one of each. **Nobody yet** means we found no accuracy test, though we may link a review or a user survey |

Results come from different tests, so two numbers in one table are rarely comparable. Many tests cover a single topic. Hosted tools also change without notice, so an old score may not describe today's product.

- **Recall** (or sensitivity) is the share of the relevant papers that the tool found
- **Precision** is the share of what the tool returned that was relevant
- **Specificity** is the share of irrelevant papers that the tool rejected
- **F1** combines precision and recall into one score, where 1 is perfect

## Hosted search assistants

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| 2Dsearch | [Site](https://www.2dsearch.com) | [2019](https://doi.org/10.1145/3295750.3298919) | Builds a Boolean search on a visual canvas in place of lines of text | We found no accuracy test. A lab study co-written by its maker found that a canvas made people explore more than a form did ([study][canvas]) | Nobody yet |
| Alfred Scholar | [Site](https://www.alfredscholar.com) | None | Answers questions from papers, builds literature tables and checks references | The vendor reports that it caught 50 of 50 retracted papers and wrongly flagged none of 50 good ones. Three of six general AI models did as well once they could search the web ([vendor test][alfred]) | Developers |
| Anara | [Site](https://anara.com) | None | Answers questions from published papers and your own files, and links each answer to its source | The vendor reports that it found 38.9% of the reference papers for biomedical questions, against 31.3% for Consensus and 26.7% for Elicit ([vendor test][anara]) | Developers |
| Asta | [Site](https://asta.allen.ai) · [Paper Finder code](https://github.com/allenai/asta-paper-finder) (Apache-2.0) · [Scholar QA code](https://github.com/allenai/ai2-scholarqa-lib) (Apache-2.0) | [2025][asta] | Ai2's research assistant. Finds papers, answers questions with citations and builds comparison tables | Paper Finder scored 39.7 on Ai2's own paper-finding test, against 26.4 for a general agent on GPT-5 | Developers |
| BGPT | [Site](https://bgpt.pro) | None | Search service for AI agents that returns methods, results and limitations drawn from the full text of papers | We found no accuracy test | Nobody yet |
| CatalystScience | [Site](https://catalystai.bio/science.html) | None | Desktop assistant for life scientists that reviews literature, queries public databases and analyses data | We found no accuracy test | Nobody yet |
| ChatAcademia | [Site](https://www.chatacademia.com) | None | Agents that search several paper databases and help with citations | We found no accuracy test | Nobody yet |
| ChatPDF | [Site](https://www.chatpdf.com) | None | Answers questions about a PDF you upload | Got 40% to 87% of treatment-group event counts right, depending on the outcome ([study][chatpdf]). Extraction was 60.3% accurate against four glaucoma reviews ([study][glaucoma]) | Independent |
| Connected Papers | [Site](https://www.connectedpapers.com) | None | Draws a graph of papers similar to one you choose | Found 7 of the 30 studies in one glaucoma review and none of the studies in three others ([study][glaucoma]) | Independent |
| Consensus | [Site](https://consensus.app) | None | Answers a question from papers and shows how far they agree | Found 9 of 23 trials for a surgery review, and 76% of the trials it returned were false positives ([study][surgery]). In another test 14 of its 50 sources were usable ([study][useful]) | Independent |
| Docr'd | [Site](https://getdocrd.com/ask-your-papers) | None | Answers questions across a library of your papers, scans included, and cites the page | We found no accuracy test | Nobody yet |
| Elicit | [Site](https://elicit.com) | None | Searches papers, screens them and fills in extraction tables | Found 39.5% of the included studies on average over four reviews, against 94.5% for the original searches ([study][elicit4]), and 33.3% over three others ([study][platforms]). Extraction reached 92% precision and recall on 30 articles ([study][elicit2nd]) | Independent |
| EvidenceHunt | [Site](https://evidencehunt.com) | None | Answers clinical questions from medical literature | Covered 81% of the must-have concepts in 12 clinical questions. The eight tools tested did not differ significantly ([study][eight]) | Independent |
| Firecrawl Research Index | [Site](https://alexandria.firecrawl.dev/providers/firecrawl-research-index) | None | Lets AI agents search PubMed, bioRxiv, medRxiv and arXiv, read passages and follow citations | We found no accuracy test | Nobody yet |
| Genei | [Site](https://www.genei.io) | None | Summarises papers and web pages and pulls out the main points | We found no accuracy test | Nobody yet |
| Google Scholar Labs | [Site](https://scholar.google.com/scholar_labs/search) | None | Google Scholar's AI search, which takes a research question and explains how each paper bears on it | We found no accuracy test. Deakin University Library judged it unsuitable for systematic reviews, partly because its searches cannot be reproduced ([review][deakinlabs]) | Nobody yet |
| Humata | [Site](https://www.humata.ai) | None | Answers questions about documents you upload | Rarely admitted that a paper lacked the answer, and drew on outside sources without citing them ([study][useful]) | Independent |
| Inciteful | [Site](https://incitefulmed.com/academic/) | None | Builds a citation network from papers you choose and ranks the papers in it | We found no accuracy test | Nobody yet |
| Iris.ai | [Site](https://iris.ai) | None | AI products for company research teams. It began as a tool that maps papers similar to one you choose | In a 2020 trial of the mapping tool, the two teams that used it scored 49 and 39 out of 60, and the team without it scored 46 ([study][iris]) | Independent |
| Jenni AI | [Site](https://jenni.ai) | None | Writing assistant that suggests text and citations | Cited at most three studies in four attempts at a systematic review ([study][glaucoma]) | Independent |
| Keenious | [Site](https://keenious.com) | None | Recommends papers that match a question or a document you give it | We found no accuracy test. A pilot asked 8 students to compare it with Google Scholar, and measured opinions only ([study][keenious]) | Nobody yet |
| Litmaps | [Site](https://www.litmaps.com) | None | Maps the papers linked to ones you choose, by citation or similar text, and alerts you to new ones | We found no accuracy test. Deakin University Library says it can add to a database search but does not replace one ([review][deakinlitmaps]) | Nobody yet |
| LitSuggest | [Site](https://www.ncbi.nlm.nih.gov/research/litsuggest/) | [2021](https://doi.org/10.1093/nar/gkab326) | Learns from papers you label and suggests new PubMed articles each week | Recall of 83.3% and precision of 76.2% on one bone research topic, after the testers tuned it ([study][litsuggest]) | Independent |
| Logically | [Site](https://logically.app) | None | Workspace for managing references, asking questions of PDFs and writing with citations. Formerly Afforai | We found no accuracy test | Nobody yet |
| MediSearch | [Site](https://medisearch.io) | None | Answers medical questions from papers and guidelines | Covered 81% of the must-have concepts in 12 clinical questions. The eight tools tested did not differ significantly ([study][eight]) | Independent |
| Multilo | [Site](https://www.multilo.com) | None | Writing workspace that finds papers, answers questions about PDFs and checks citations | We found no accuracy test | Nobody yet |
| NotebookLM | [Site](https://notebooklm.google) | None | Answers questions from sources you upload | Treated 77% of passing mentions as substantial coverage, and altered the wording of 7 of 101 quotations ([study][plume]). Screened documents with 73.8% accuracy ([study][ksr]) | Independent |
| Open Knowledge Maps | [Site](https://openknowledgemaps.org) · [Code](https://github.com/OpenKnowledgeMaps/Headstart) (MIT) | [2016](https://doi.org/10.12685/027.7-4-2-157) | Groups papers on a topic into a visual map | We found no accuracy test | Nobody yet |
| OpenEvidence | [Site](https://www.openevidence.com) | None | Answers clinicians' questions from medical literature | 50.8% of its conclusions contained a fact that contradicted the matching Cochrane review, though it could reach that review ([study][scicon]). It still had the best F1 in that test, at 0.52 | Independent |
| OpenRead | [Site](https://www.openread.academy) | None | Searches papers, compares them and answers questions about them | Asked for a short review of one topic, it left journal submission instructions in the text and gave no standard reference list ([study][ereading]) | Independent |
| Paper Digest | [Site](https://www.paperdigest.org) | None | Writes literature reviews and paper summaries, and sends daily alerts | We found no accuracy test that scores it alone. A pilot tested it with other AI review writers, and as a group they did worse than human authors ([study][clinreviews]) | Nobody yet |
| Paperguide | [Site](https://paperguide.ai) | None | Searches papers, writes research reports and runs systematic review steps | We found no accuracy test | Nobody yet |
| Papers (app.nz) | [Site](https://papers.app.nz) | None | Searches machine learning papers and links each one to its code, methods and datasets | We found no accuracy test | Nobody yet |
| PubTator 3.0 | [Site](https://www.ncbi.nlm.nih.gov/research/pubtator3/) | [2024](https://doi.org/10.1093/nar/gkae235) | US government search engine that finds papers by gene, disease, drug and the relations between them | On 12 paired queries it found more articles than PubMed or Google Scholar, and more of its top 20 results were relevant | Developers |
| R Discovery | [Site](https://discovery.researcher.life) | None | Recommends papers from your interests, and searches, summarises and translates them | We found no accuracy test | Nobody yet |
| ResearchHub (Prism) | [Site](https://ai-4-research.vercel.app) | [2026](https://arxiv.org/abs/2610.28636) | Recommends medRxiv preprints from a reader's profile or a query | Beat the SPECTER2 search model by 12.4 points on recall in the top 10 | Developers |
| ResearchPal | [Site](https://researchpal.co) | None | Finds papers, drafts literature reviews, answers questions about PDFs and checks citations | We found no accuracy test | Nobody yet |
| ResearchRabbit | [Site](https://www.researchrabbit.ai) | None | Suggests papers linked to a collection you build, and maps them. Litmaps [bought it](https://itbrief.co.nz/story/litmaps-acquires-researchrabbit-raises-1-million-for-ai) in 2025 | We found no accuracy test. A case study on darknet research said it saved time but was limited in coverage ([study][rabbit]) | Nobody yet |
| Researchzy | [Site](https://researchzy.com) | None | Agent on a hosted machine that finds and reads papers, runs analyses and writes them up | We found no accuracy test | Nobody yet |
| Scholarcy | [Site](https://www.scholarcy.com) | None | Summarises papers | We found no accuracy test. In a survey, 35 postgraduates found it convenient but had concerns about the quality of its summaries ([survey][scholarcy]) | Nobody yet |
| ScienceOS | [Site](https://www.scienceos.ai) | None | Answers questions from papers and uploaded PDFs | Rarely admitted that a paper lacked the answer, and drew on outside sources without citing them ([study][useful]) | Independent |
| SciSpace | [Site](https://scispace.com) | None | Searches papers, explains PDFs and builds comparison tables | Found at most 11 of 32 trials for an allergy review when used alone ([study][allergy]). Scored about 85% or higher on 100 computer science questions ([study][asta]) | Independent |
| SciSummary | [Site](https://scisummary.com) | None | Summarises papers section by section, figures included | We found no accuracy test | Nobody yet |
| Scite | [Site](https://scite.ai) | None | Shows whether later papers support or dispute a claim, and answers questions | Found 1 of 32 trials for an allergy review ([study][allergy]). 20% of the articles it returned on four clinical topics were relevant ([study][cardio]) | Independent |
| Semantic Scholar | [Site](https://www.semanticscholar.org) | None | Ai2's free search engine for papers, with short AI summaries and citation links | Its index held 98.3% of the articles behind one international guideline, against 93.0% for PubMed ([study][coverage]). The study did not test how well its search finds them | Independent |
| Sourcely | [Site](https://www.sourcely.net) | None | Finds papers to support text that you paste in | We found no accuracy test | Nobody yet |
| Suppr | [Site](https://suppr.wilddata.cn) | None | Chinese-language search of PubMed and OpenAlex that also translates papers and writes reviews | We found no accuracy test | Nobody yet |
| Thalia | [Site](https://www.nactem.ac.uk/Thalia/) | [2019](https://doi.org/10.1093/bioinformatics/bty871) | Free search engine that matches concepts, such as genes and diseases, in PubMed abstracts | On precision medicine queries, 42.7% of its top 10 results were relevant, against 40.3% for a plain text search | Developers |
| Undermind | [Site](https://www.undermind.ai) | None | Runs a long agent search and ranks the papers it finds | The vendor reports 73% recall on 23 user queries, with an LLM as the judge ([vendor test][undermind]). It covered 94% of the must-have concepts in 12 clinical questions, but the eight tools tested did not differ significantly ([study][eight]) | Both |
| Vellum | [Site](https://vellum.samuelzhu.xyz) | None | Screens papers from leading AI conferences against your question and quotes the evidence | We found no accuracy test | Nobody yet |
| WisPaper | [Site](https://wispaper.ai) | [2025](https://arxiv.org/abs/2512.06879) | Checks each search result against criteria drawn from your question | Judged those criteria with 93.7% accuracy, against 73.2% for the best baseline. Found 22.3% of the core papers behind 72 surveys | Developers |

## General deep research agents

These agents search the open web and are not built for literature reviews, but people use them for that.

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| Auto-Deep-Research | [Code](https://github.com/HKUDS/Auto-Deep-Research) (no licence) | [2025](https://arxiv.org/abs/2502.05957) | Open-source agent that browses the web and works with files, and runs on most models | The makers report good results for the framework behind it on GAIA, a test of general assistant tasks. We found no test on literature reviews | Developers |
| Claude Research | [Site](https://www.anthropic.com/news/research) | None | Anthropic's agent for long cited reports | 60.7% of the checkable statements in its reports were right in one test, the second lowest of nine agents ([study][dreval]). A second test gave 69.8%, against 83.3% for OpenAI Deep Research ([study][miroeval]). The testers make a rival agent, MiroThinker | Independent |
| Deep Research (dzhng) | [Code](https://github.com/dzhng/deep-research) (MIT) | None | Small open-source agent that repeats web searches and writes a report | We found no accuracy test | Nobody yet |
| Deep Research (u14app) | [Site](https://research.u14.app) · [Code](https://github.com/u14app/deep-research) (MIT) | None | Open-source web app that writes research reports with the model you choose | We found no accuracy test | Nobody yet |
| DeepSearcher | [Site](https://zilliztech.github.io/deep-searcher/) · [Code](https://github.com/zilliztech/deep-searcher) (Apache-2.0) | None | Open-source agent that answers questions from your own files as well as the web | The project tested recall on 50 general questions and shows it only as a chart ([project results][deepsearcher]). We found no test on literature reviews | Developers |
| DeerFlow | [Site](https://deerflow.tech) · [Code](https://github.com/bytedance/deer-flow) (MIT) | None | ByteDance's open-source agent for research, code and reports | A version that the testers modified, running on GPT-5, averaged 72.9 out of 100 on LiveResearchBench, against 62.9 for OpenAI Deep Research on o3 ([study][live]). An LLM was the judge | Independent |
| Enterprise Deep Research | [Code](https://github.com/SalesforceAIResearch/enterprise-deep-research) (Apache-2.0) | [2025](https://arxiv.org/abs/2510.17797) | Salesforce's open-source agent for company reports, with a separate agent for academic search | An LLM judge preferred its reports to those of OpenAI Deep Research on 71.6% of business questions. We found no test on literature reviews | Developers |
| Feynman | [Site](https://feynman.is) · [Code](https://github.com/Companion-Inc/feynman) (MIT) | None | Open-source agent that reads papers, searches the web and writes cited drafts from the command line | We found no accuracy test. The code includes a 12-question check, but we found no published scores | Nobody yet |
| Gemini Deep Research | [Site](https://gemini.google/overview/deep-research/) | None | Google's agent for long cited reports | Found 16 of the 102 articles in one published review ([study][plume]). Recovered 3.6% of the references behind 100 published surveys, at 14.5% precision ([study][reportbench]) | Independent |
| GPT Researcher | [Site](https://gptr.dev) · [Code](https://github.com/assafelovic/gpt-researcher) (Apache-2.0) | None | Open-source agent that writes cited reports from the web or local files | Included 30.3% of the studies in published meta-analyses, at 76.7% precision, using a search index that the test supplied ([study][metasyn]) | Independent |
| Grok DeepSearch | [Site](https://grok.com) | None | Agent in the Grok chatbot that searches the web and writes cited reports | Its Deeper Search mode had a citation accuracy of 83.6%, against 90.2% for Perplexity ([study][drbench]). In a later test 63.7% of its checkable statements were right, the lowest of 13 agents ([study][miroeval]). The testers make a rival agent, MiroThinker | Independent |
| Kimi-Researcher | [Site](https://moonshotai.github.io/Kimi-Researcher/) | None | Moonshot AI's agent for long cited reports | 65.4% of the checkable statements in its reports were right, against 83.3% for OpenAI Deep Research ([study][miroeval]). The testers make a rival agent, MiroThinker | Independent |
| Kosmos | [Site](https://edisonscientific.com) | [2025](https://arxiv.org/abs/2511.02824) | Edison Scientific's agent that searches papers and analyses a dataset for up to 12 hours, then writes a cited report | Outside scientists judged 79.4% of the statements in its reports accurate, in a test that the makers ran | Developers |
| Local Deep Research | [Code](https://github.com/LearningCircuit/local-deep-research) (MIT) | None | Open-source agent that can run on your own machine and searches arXiv, PubMed and the web | The project reports about 95% on SimpleQA, a test of short factual questions ([project results][ldr]). We found no test on literature reviews | Developers |
| Manus | [Site](https://manus.im) | None | Hosted general agent that also writes research reports | 82.3% of the checkable statements in its reports were right in one test, the highest of nine agents ([study][dreval]). A second test gave 72.6%, against 83.3% for OpenAI Deep Research ([study][miroeval]). The testers make a rival agent, MiroThinker | Independent |
| Microsoft 365 Copilot Researcher | [Site](https://www.microsoft.com/en-us/copilot/blog/2025/03/25/introducing-researcher-and-analyst-in-microsoft-365-copilot/) | None | Microsoft's agent for reports drawn from the web and your work files | Microsoft reports a score 13.88% above that of Perplexity on DRACO, a set of 100 research tasks ([vendor test][copilot]). We found no test on literature reviews | Developers |
| MiroThinker | [Site](https://miromind.ai) · [Code](https://github.com/MiroMindAI/MiroThinker) (Apache-2.0) | [2025](https://arxiv.org/abs/2511.11793) | Open model and agent for long web research | In the makers' own test, 79.4% of the checkable statements from version 1.7 were right, against 83.3% for OpenAI Deep Research ([study][miroeval]). We found no test on literature reviews | Developers |
| Open Deep Research | [Code](https://github.com/langchain-ai/open_deep_research) (MIT, archived) | None | LangChain's open-source deep research agent | Included 27.2% of the studies in published meta-analyses, at 75.6% precision, using a search index that the test supplied ([study][metasyn]) | Independent |
| Open Deep Research (Firecrawl) | [Code](https://github.com/nickscamara/open-deep-research) (custom licence) | None | Open-source web app that writes reports from pages collected by Firecrawl. Its last update was in May 2025 | We found no accuracy test | Nobody yet |
| OpenAI Deep Research | [Site](https://openai.com/index/introducing-deep-research/) | None | OpenAI's agent for long cited reports | Found 40 of the 102 articles in one published review ([study][plume]). Recovered 3.3% of the references behind 100 published surveys, at 38.5% precision ([study][reportbench]) | Independent |
| OpenDeepSearch | [Code](https://github.com/sentient-agi/OpenDeepSearch) (Apache-2.0) | [2025](https://arxiv.org/abs/2503.20201) | Open-source search agent that runs on the model you choose | Got 88.3% right on SimpleQA, a test of short factual questions, when it ran on DeepSeek-R1. We found no test on literature reviews | Developers |
| OpenResearcher | [Code](https://github.com/TIGER-AI-Lab/OpenResearcher) (no licence) | [2026](https://arxiv.org/abs/2603.20278) | Open model for long web research, released with its training data | Got 54.8% right on BrowseComp-Plus, a test of facts that are hard to find. We found no test on literature reviews | Developers |
| Perplexity | [Site](https://www.perplexity.ai) | None | Answer engine with a deep research mode | 15 of the 68 sources it returned for one question were usable ([study][useful]). In deep research mode its citation accuracy was 90.2%, against 81.4% for Gemini and 78.0% for OpenAI ([study][drbench]) | Independent |
| Qwen Deep Research | [Site](https://chat.qwen.ai/?inputFeature=deep_research) | None | Alibaba's agent for long cited reports | 72.4% of the checkable statements in its reports were right, against 76.2% for OpenAI Deep Research and 82.3% for Manus ([study][dreval]) | Independent |
| Tongyi DeepResearch | [Site](https://tongyi-agent.github.io/blog/introducing-tongyi-deep-research/) · [Code](https://github.com/Alibaba-NLP/DeepResearch) (Apache-2.0) | [2025](https://arxiv.org/abs/2510.24701) | Alibaba's open model for long web research | Got 43.4% right on BrowseComp, a test of facts that are hard to find online. We found no test on literature reviews | Developers |
| WebThinker | [Code](https://github.com/RUC-NLPIR/WebThinker) (MIT) | [2025](https://arxiv.org/abs/2504.21776) | Open model that searches the web and drafts a report as it reasons | Got 48.5% right on GAIA, a test of general assistant tasks, against 67.4% for OpenAI Deep Research. We found no test on literature reviews | Developers |

## Open-source search and question answering

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| Agentic Hybrid RAG | [Code](https://github.com/Kamaleswaran-Lab/Agentic-Hybrid-Rag) (no licence) | [2025](https://arxiv.org/abs/2508.05660) | Chooses between a citation graph and a text index to answer a question | Context precision rose by 0.56 over a fixed baseline, on 40 synthetic questions about one topic | Developers |
| ALMa | [Site](https://costantinoai.github.io/alma-library-manager/) · [Code](https://github.com/costantinoai/alma-library-manager) (custom licence) | None | Paper library you host yourself, which follows authors and topics and suggests related work | We found no accuracy test | Nobody yet |
| Aria | [Code](https://github.com/lifan0127/ai-research-assistant) (AGPL-3.0) | None | Zotero plugin that answers questions about your library with an LLM. Its last update was in April 2025 | We found no accuracy test | Nobody yet |
| arXiv MCP Server | [Code](https://github.com/blazickjp/arxiv-mcp-server) (Apache-2.0) | None | Lets an AI assistant search arXiv and download and read its papers | We found no accuracy test | Nobody yet |
| AutoSearch | [Site](https://www.autosearch.dev/) · [Code](https://github.com/0xmariowu/Autosearch) (MIT) | None | Lets an AI agent search 40 sources, including arXiv, PubMed and OpenAlex | We found no accuracy test | Nobody yet |
| ChatPaper | [Site](https://academic.chatpaper.top) · [Code](https://github.com/kaixindelele/ChatPaper) (custom licence) | None | Summarises arXiv papers and PDFs with an LLM, and translates and polishes drafts | We found no accuracy test | Nobody yet |
| Clinfo.ai | [Code](https://github.com/som-shahlab/Clinfo.AI) (MIT) | [2023](https://arxiv.org/abs/2310.16146) | Answers medical questions from PubMed abstracts | Its Claude Sonnet summaries did not differ significantly from specialists' on 10 headache questions ([study][headache]). The demo site did not load in December 2026 | Developers |
| findpapers | [Code](https://github.com/jonatasgrosman/findpapers) (MIT) | None | Python library that sends one query to eight paper databases and merges the duplicates | We found no accuracy test | Nobody yet |
| LitLLM | [Site](https://litllm.github.io) · [Code](https://github.com/LitLLM/LitLLM) (Apache-2.0) | [2024](https://arxiv.org/abs/2412.15249) | Finds papers from an abstract and drafts a related-work section | Its search found at most 9.8% of the references in the original papers. Writing from a plan cut cases of invented content from 16 to 6 | Developers |
| Lune Research | [Site](https://luneresearch.com) · [Code](https://github.com/RetrogradeLabs/lune-mcp-server) (MIT) | None | Lets an AI agent search the full text of computer science conference papers and trace citations. The code connects to a hosted service | We found no accuracy test | Nobody yet |
| Nodus | [Site](https://nodusresearch.com) · [Code](https://github.com/jorgepb96/nodus-research) (AGPL-3.0) | None | Desktop workspace that searches your own sources and maps the ideas in them | We found no accuracy test | Nobody yet |
| Open Paper | [Site](https://openpaper.ai) · [Code](https://github.com/khoj-ai/openpaper) (AGPL-3.0) | None | Workspace that answers questions about your papers and links each answer to a passage | We found no accuracy test of the tool. Its makers published a test of the models that can run it ([study][researchqa]) | Nobody yet |
| OpenAlex MCP Server | [Code](https://github.com/oksure/openalex-research-mcp) (MIT) | None | Lets an AI assistant search OpenAlex and follow citations | We found no accuracy test | Nobody yet |
| OpenScholar | [Code](https://github.com/AkariAsai/OpenScholar) (Apache-2.0) | [2024](https://arxiv.org/abs/2411.14199) | Answers scientific questions with citations from open-access papers | Experts preferred its GPT-4o version to answers written by other experts 70% of the time | Developers |
| Paper Search MCP | [Code](https://github.com/openags/paper-search-mcp) (MIT) | None | Lets an AI assistant search arXiv, PubMed, bioRxiv and other sources and download papers. It can also use Sci-Hub, which is off by default | We found no accuracy test | Nobody yet |
| paperai | [Code](https://github.com/neuml/paperai) (Apache-2.0) | None | Asks the same questions of many medical or scientific papers and puts the answers in a report | We found no accuracy test | Nobody yet |
| PaperQA2 | [Code](https://github.com/Future-House/paper-qa) (Apache-2.0) | [2024](https://arxiv.org/abs/2409.13740) | Agent that searches papers, gathers evidence and answers with citations | 85.2% precision and 66.0% accuracy on 248 biology questions, against 73.8% and 67.7% for experts. The tested version used some tools that are not in the package | Developers |
| PaperScout | [Code](https://github.com/AgentR1/PaperScout) (no licence) | [2026](https://arxiv.org/abs/2601.10029) | Search agent that decides when to search again and when to follow citations | Recall of 0.57 on 50 researchers' queries, against 0.54 for PaSa | Developers |
| paperscraper | [Site](https://jannisborn.github.io/paperscraper/) · [Code](https://github.com/jannisborn/paperscraper) (MIT) | None | Python library that searches PubMed and preprint servers and downloads papers | We found no accuracy test | Nobody yet |
| PapersGPT | [Site](https://www.papersgpt.com) · [Code](https://github.com/papersgpt/papersgpt-for-zotero) (AGPL-3.0) | None | Zotero plugin that answers questions across your library and drafts literature reviews | We found no accuracy test. The makers publish a speed test | Nobody yet |
| PaSa | [Site](https://pasa-agent.ai) · [Code](https://github.com/bytedance/pasa) (Apache-2.0) | [2025](https://arxiv.org/abs/2501.10120) | Search agent that reads papers and follows their references | Recall of 0.61 and precision of 0.51 on 50 researchers' queries. The PaperScout authors measured recall of 0.54 on the same queries ([study][paperscout]) | Both |
| PubMed MCP Server | [Code](https://github.com/JackKuo666/PubMed-MCP-Server) (MIT) | None | Lets an AI assistant search PubMed and read the records | We found no accuracy test | Nobody yet |
| Queryome | [Code](https://github.com/kiharalab/queryome) (GPL-3.0) | [2026](https://doi.org/10.1186/s13326-026-00366-5) | Team of agents that answers biomedical questions and writes reviews | Scored 52 on a review-writing test marked by LLMs, against about 50 for OpenAI and Perplexity and 34.4 for Scite | Developers |
| Zotero MCP | [Site](https://stevenyuyy.com/zotero-mcp/) · [Code](https://github.com/54yyyu/zotero-mcp) (MIT) | None | Lets an AI assistant search, read and summarise your Zotero library | We found no accuracy test | Nobody yet |
| zotero-gpt | [Code](https://github.com/MuiseDestiny/zotero-gpt) (AGPL-3.0) | None | Zotero plugin that answers questions about a paper, summarises it and translates it | We found no accuracy test | Nobody yet |

## Building a search strategy

These tools help you build, test or translate a Boolean search, which joins its terms with AND, OR and NOT. MeSH terms are the subject headings that PubMed gives its papers.

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| CiteSource | [Site](https://eshackathon.org/projects/citesource/) · [Code](https://github.com/ESHackathon/CiteSource) (GPL-3.0) | [2026](https://doi.org/10.1017/rsm.2026.10084) | R package and web app that shows which database or search string found each included paper | We found no accuracy test | Nobody yet |
| litsearchr | [Site](https://elizagrames.github.io/litsearchr/) · [Code](https://github.com/elizagrames/litsearchr) (no licence) | [2019](https://doi.org/10.1111/2041-210X.13268) | R package that suggests search terms from the words that occur together in papers on the topic | Performed as well as the searches in published environmental reviews, and cut the work from 17 to 34 hours to under 2 | Developers |
| Medline Transpose | [Site](https://medlinetranspose.github.io) | [2019](https://doi.org/10.1002/jrsm.1314) | Free web page that converts a search between Ovid MEDLINE and PubMed | We found no accuracy test | Nobody yet |
| MeSH on Demand | [Site](https://meshb.nlm.nih.gov/MeSHonDemand) | None | US National Library of Medicine page that suggests MeSH terms for a pasted abstract | We found no accuracy test. A case study of 16 text-mining tools rated it not very useful for building a search ([study][mining]) | Nobody yet |
| Polyglot Search Translator | [Site](https://polyglot.sr-accelerator.com) | [2020](https://doi.org/10.5195/jmla.2020.834) | Free web page that rewrites a search for other databases. Now also part of TERA | In a randomised trial, 16 people took 31 minutes to translate a search with it and 45 minutes by hand. They made 8.6 errors against 14.6 | Developers |
| PubReMiner | [Site](https://hgserver2.amc.nl/cgi-bin/miner/miner2.cgi) | None | Counts the words and MeSH terms in a set of PubMed records, to suggest search terms | Over 12 reviews, searches built from its counts generally found fewer relevant studies than a librarian's own search. They were quicker to build ([study][pubreminer]) | Independent |
| searchbuildR | [Code](https://github.com/IQWiG/searchbuildR) (GPL-3.0) | [2024](https://doi.org/10.1002/cesm.12078) | R app that picks search terms by comparing relevant papers with a random sample of PubMed | Found every search term that its makers' earlier paid software, WordStat, had found | Developers |
| searchrefiner | [Site](https://ielab.io/searchrefiner) · [Code](https://github.com/ielab/searchrefiner) (MIT) | [2018](https://doi.org/10.1145/3269206.3269215) | Draws a Boolean search as a diagram, so that you can see what each part of it finds | We found no accuracy test | Nobody yet |
| Yale MeSH Analyzer | [Site](https://mesh.med.yale.edu) | None | Free web page that compares the MeSH terms of up to 20 PubMed records | We found no accuracy test. A case study rated it one of the two most useful of 16 text-mining tools for building a search ([study][mining]) | Nobody yet |

## Survey and related-work writers

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| Academic Research Plugin | [Code](https://github.com/JeanDiable/academic-research-plugin) (MIT) | None | Claude Code plugin with skills for literature surveys, paper reviews and citations | We found no accuracy test | Nobody yet |
| Academic Research Skills | [Code](https://github.com/Imbad0202/academic-research-skills) (custom licence) | None | Claude Code skills that help you research, write, review and revise a paper | We found no accuracy test | Nobody yet |
| Agent Research Skills | [Code](https://github.com/lingzhi227/agent-research-skills) (no licence) | None | 31 Claude Code skills that run from literature search to writing and slides | We found no accuracy test | Nobody yet |
| AI-Powered Literature Review Skills | [Code](https://github.com/stephenlzc/AI-Powered-Literature-Review-Skills) (MIT) | None | Agent skill that searches databases through a browser, including CNKI and Web of Science, and writes a review in Chinese citation style | We found no accuracy test | Nobody yet |
| AutoSurvey | [Code](https://github.com/AutoSurveys/AutoSurvey) (no licence) | [2024](https://arxiv.org/abs/2406.10252) | Writes a full survey from a topic, section by section | 82% citation recall and 77% precision, against 86% and 78% for human surveys. A later test scored its citation faithfulness at 0.03, against 0.47 for human surveys ([study][bloom]) | Both |
| AutoSurvey2 | [Code](https://github.com/annihi1ation/auto_research) (no licence) | [2025](https://arxiv.org/abs/2510.26012) | Plans, writes and typesets a survey | Averaged 2.33 out of 5 over ten disciplines, against 3.66 for Gemini Deep Research ([study][lens]) | Independent |
| ClaimWriter | [Code](https://github.com/SalesforceAIResearch/claimwriter-deep-research) (custom licence) | [2026](https://arxiv.org/abs/2608.28643) | Rewrites deep research reports from a checked list of claims | Its hallucination score fell from 15.9 to 5.0 on one host agent, where lower is better | Developers |
| claude-scholar | [Code](https://github.com/Galaxy-Dawn/claude-scholar) (MIT) | None | Skills for Claude Code and similar agents that cover literature review, experiments and writing | We found no accuracy test | Nobody yet |
| DAS | [Code](https://github.com/ZhikaiXu24/DAS) (Apache-2.0) | [2026](https://arxiv.org/abs/2608.18034) | Plans, writes and revises a survey in a loop | Experts preferred it to AutoSurvey on 19 of 21 topics | Developers |
| Dynamic Survey Framework | [Code](https://github.com/furkanmumcu/Dynamic-Survey-Framework) (MIT) | [2026](https://arxiv.org/abs/2602.04071) | Adds new papers to a finished survey without rewriting it | 10% of its edits contained an error in a blinded check, against 43% and 63% for two baselines | Developers |
| InteractiveSurvey | [Site](https://technicolorguo.github.io/InteractiveSurvey/) · [Code](https://github.com/TechnicolorGUO/InteractiveSurvey) (Apache-2.0) | [2025](https://arxiv.org/abs/2504.08762) | Writes a survey and lets you edit the references and outline as it goes | Averaged 2.95 out of 5 over ten disciplines, against 3.66 for Gemini Deep Research ([study][lens]) | Independent |
| IterSurvey | [Code](https://github.com/HancCui/IterSurvey_Autosurveyv2) (no licence) | [2025](https://arxiv.org/abs/2510.21900) | Updates the outline as it reads, then writes the survey | Citation recall of 0.70 against 0.64 for AutoSurvey, with equal precision | Developers |
| Lit Review Outline | [Site](https://www.literaturereviewai.online) | None | Builds a review outline from a topic or your PDFs, with a quote and page for each point from a PDF. In beta | We found no accuracy test | Nobody yet |
| LLMxMapReduce-V2 | [Code](https://github.com/thunlp/LLMxMapReduce) (Apache-2.0) | [2025](https://arxiv.org/abs/2504.05732) | Merges very large sets of papers into one long article | Best citation faithfulness of four survey writers, at 0.37 against 0.47 for human surveys ([study][bloom]). Best outlines in another test ([study][surveybench]) | Independent |
| MA-RWG | [Code](https://github.com/Felix-liu0989/Multi_Agents_for_Citation_Verification) (no licence) | [2026](https://doi.org/10.24963/ijcai.2026/656) | Groups papers by theme, then writes and checks a related-work section | Claim precision of 0.90, against 0.39 for LitLLM and 0.92 for a simple retrieval baseline | Developers |
| MedSci Skills | [Site](https://aperivue.com/skills) · [Code](https://github.com/Aperivue/medsci-skills) (MIT) | [2026](https://arxiv.org/abs/2606.09500) | Skills that let AI agents draft medical papers, check the references and audit them against reporting guidelines | Its checks caught all 27 errors planted in manuscripts, against 11 for an LLM given a single prompt. We found no test of its literature searches | Developers |
| OpenDraft | [Site](https://opendraft.xyz) · [Code](https://github.com/federicodeponte/opendraft) (MIT) | None | Writes a paper and checks each citation against Crossref, OpenAlex and Semantic Scholar | We found no accuracy test | Nobody yet |
| ScholarCopilot | [Code](https://github.com/TIGER-AI-Lab/ScholarCopilot) (MIT) | [2025](https://arxiv.org/abs/2504.00824) | Model that suggests text and citations as you write a paper | Its first choice of citation was right 40.1% of the time, against 15.0% for the E5-Mistral search model | Developers |
| STORM | [Site](https://storm.genie.stanford.edu) · [Code](https://github.com/stanford-oval/storm) (MIT) | [2024](https://arxiv.org/abs/2402.14207) | Researches a topic from several points of view and writes a Wikipedia-style article | Wikipedia editors preferred it to a retrieval baseline in 26 of 40 judgements. Scored 78.3 on 100 computer science questions, where the best tools scored about 85 or higher ([study][asta]) | Both |
| SurveyForge | [Code](https://github.com/InternScience/SurveyForge) (no licence) | [2025](https://arxiv.org/abs/2503.04629) | Learns outlines from human surveys, then writes with a memory of past sections | Covered 46% of the expected references at best, against 63% for human surveys. The best of the survey writers over ten disciplines, at 3.47 out of 5 ([study][lens]) | Both |
| SurveyGen (QUAL-SG) | [Code](https://github.com/tongbao96/SurveyGen) (Apache-2.0) | [2025](https://arxiv.org/abs/2508.17647) | Weighs the quality of each paper when it picks references | Citation F1 of 16.7% against the references in 120 human surveys | Developers |
| SurveyGraph | [Code](https://github.com/xzzvsxd/SurveyGraph) (MIT) | [2026](https://arxiv.org/abs/2610.31317) | Builds a graph of methods and papers, then writes the survey from it | 80.6% of 160 sampled sentences were fully or partly backed by their source | Developers |
| SurveyX | [Site](https://surveyx.cn) · [Code](https://github.com/IAAR-Shanghai/SurveyX) (no licence) | [2025](https://arxiv.org/abs/2502.14776) | Sorts papers into attribute trees, then writes the survey | Citation faithfulness of 0.29, against 0.47 for human surveys ([study][bloom]). Took 44 to 48 minutes a survey in another test ([study][deepsurvey]) | Independent |

## Screening and removing duplicates

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| Abstrackr | [Site](http://abstrackr.cebm.brown.edu) · [Code](https://github.com/bwallace/abstrackr-web) (no licence) | [2012](https://doi.org/10.1145/2110363.2110464) | Learns from your decisions and ranks the remaining abstracts | Missed a median 1% of relevant records over three reviews when it backed up one human, and 5% when it worked alone ([study][gates]) | Independent |
| ai-sr-litscreen | [Code](https://github.com/openbfs/ai-sr-litscreen) (MIT) | [2026](https://doi.org/10.21203/rs.3.rs-10909832/v1) | LLM workflows for screening abstracts at low cost | 96.4% sensitivity with 80.4% less work over eight datasets | Developers |
| AiReview | [Site](https://aireview.ielab.io) · [Code](https://github.com/ielab/ai-review) (AGPL-3.0) | [2025](https://arxiv.org/abs/2504.04193) | Lets you choose how an LLM helps with abstract screening. The live version is open on request | We found no accuracy test | Nobody yet |
| AIscreenR | [Site](https://mikkelvembye.github.io/AIscreenR/) · [Code](https://github.com/MikkelVembye/AIscreenR) (GPL-3.0) | [2025](https://doi.org/10.1037/met0000769) | R package that uses GPT models as a second screener | Recall of 0.80 to 0.98 on three reviews. Human screeners averaged 0.78 to 0.88 over 22 reviews | Developers |
| ASReview | [Site](https://asreview.ai) · [Code](https://github.com/asreview/asreview) (Apache-2.0) | [2021](https://doi.org/10.1038/s42256-020-00287-7) | Learns from your decisions and puts likely relevant papers first | Saved 20% to 31% of the work at 95% recall on one education review ([study][analytics]), and 70% on average over seven health technology datasets ([study][makita]) | Independent |
| ASySD | [Site](https://camaradesuk.github.io/ASySD/) · [Code](https://github.com/camaradesuk/ASySD) (GPL-3.0) | [2023](https://doi.org/10.1186/s12915-023-01686-z) | R package and web app that removes duplicate records | Found 95% to 99% of duplicates in five datasets. In a later test of eight tools, co-written by its lead author, it missed the fewest duplicates (34) but wrongly removed the most unique records (22) ([study][dedup8]) | Developers |
| Bio-SIEVE | [Code](https://github.com/ambroser53/Bio-SIEVE) (no licence) | [2023](https://arxiv.org/abs/2308.06610) | Open models fine-tuned on Cochrane screening decisions | 82% accuracy on held-out Cochrane reviews, against 60% for ChatGPT | Developers |
| ChatGPT Screener | [Code](https://github.com/mahbodez/chatgpt_screener) (custom licence) | [2024](https://doi.org/10.1186/s12874-024-02203-8) | Script that scores abstracts with GPT-3.5 | Sensitivity of 0.95 and specificity of 0.65 on 1,198 radiology abstracts | Developers |
| Cochrane RCT Classifier | [Site](https://www.cochrane.org/authors/write-your-review/screen4me) | [2021](https://doi.org/10.1016/j.jclinepi.2020.11.003) | Removes records that are unlikely to be randomised trials. Part of Cochrane's Screen4Me service and also built into Covidence | Kept 99.5% of 44,007 trials in the makers' test, but only 8% of what it kept from a separate set were trials. In an independent test it kept 99.64% of trials and left more to read than standard search filters did ([study][rctfilter]) | Both |
| Colandr | [Site](https://www.colandrcommunity.com) · [Code](https://github.com/datakind/permanent-colandr-back) (MIT) | None | Free platform that sorts abstracts by likely relevance as you screen | Found 31.5% of the 254 relevant records after a quarter of the screening, when chance alone would give 25% ([study][six]) | Independent |
| Covidence | [Site](https://www.covidence.org) | None | Hosted platform for running a systematic review with a team | Cut abstract screening by 48% and 55% at 95% sensitivity in two cancer guideline updates ([study][covidence]) | Independent |
| Deduklick | [Site](https://www.risklick.ch/deduklick) | [2022](https://doi.org/10.1186/s13643-022-02045-9) | Paid service that removes duplicate records without manual checks | Found 99.51% of duplicates in eight datasets, in the makers' test. In a test co-written by the makers of rival tools, it missed 81 duplicates and wrongly removed 11 unique records out of 26,778 ([study][dedup8]) | Both |
| DenseReviewer | [Site](https://densereviewer.ielab.io) · [Code](https://github.com/ielab/densereviewer) (AGPL-3.0) | [2025](https://arxiv.org/abs/2502.03400) | Ranks abstracts with dense retrieval and learns from your feedback | The authors say the method beat earlier active learning in their previous work | Developers |
| DistillerSR | [Site](https://www.distillersr.com) | None | Hosted platform for running a systematic review with a team | Missed a median 2% of relevant records over three reviews when it backed up one human, and 97% when it worked alone ([study][gates], 2019) | Independent |
| DoCTER | [Site](https://www.icf-docter.com) | None | ICF's free tool that groups and ranks records from examples you have labelled | We found no accuracy test. One team used it to exclude 5,056 of 9,834 records unread ([study][docter]) | Nobody yet |
| EasySLR | [Site](https://www.easyslr.com) | None | Hosted platform for running a systematic review, with an AI reviewer | In the makers' test on four reviews, the AI found 80% to 100% of the relevant abstracts ([poster][easyslr]). In an independent test it found 59% to 80% in clinical reviews, and wrongly excluded 81% in an economic one ([poster][yhec]) | Both |
| EPPI-Reviewer | [Site](https://eppi.ioe.ac.uk/EPPIReviewer-Web) | None | Platform for systematic reviews, with GPT-4o screening and extraction | GPT-4o inside it kept every study that was later included at full text in one living review ([study][galenos]). GPT-4 extraction was 72% to 82% accurate by field ([study][eppigpt]) | Developers |
| FAST2 | [Code](https://github.com/fastread/src) (MIT) | [2019](https://doi.org/10.1016/j.eswa.2018.11.021) | Learns from your decisions, ranks the remaining abstracts and estimates when to stop. Its earlier version was called FASTREAD | Found 95% of the relevant papers in four software engineering reviews after 290 to 630 abstracts, out of 1,704 to 8,911 | Developers |
| GEN-SYS | [Code](https://github.com/RohanSanghera/GEN-SYS) (no licence) | [2024](https://arxiv.org/abs/2411.02451) | Combines several LLMs to screen abstracts without examples | The best pairings missed nothing on 800 records. Precision fell to between 0.4% and 9.6% on all 119,695 records | Developers |
| LARS-GPT | [Code](https://github.com/xiangmingcai/LARS) (no licence) | [2023](https://doi.org/10.1101/2023.09.06.23295072) | Screens abstracts with one prompt for each criterion | Mean recall of 0.88 with the best prompts, for 40% less work over four meta-analyses | Developers |
| Loon Lens | [Site](https://loonbio.com) | [2025](https://doi.org/10.1016/j.jval.2025.09.008) | Commercial agent that screens abstracts without human labels | The makers report 98.9% sensitivity on 3,796 records from eight reviews. An independent team found it kept 40 of the 61 abstracts that humans kept in one review ([study][loon]) | Both |
| MechaScreener | [Site](https://tera-tools.com) · [Paper code](https://github.com/IEBH/mechascreener-paper) (MIT) | [2026](https://doi.org/10.1017/rsm.2026.10124) | LLM screening inside the TERA review tools | Kept every included study in 10 Cochrane reviews, with specificity of 0.61 | Developers |
| metagear | [Site](https://cran.r-project.org/package=metagear) | [2016](https://doi.org/10.1111/2041-210X.12472) | R package that shares abstracts among reviewers and helps them screen and extract data | We found no accuracy test | Nobody yet |
| MetaScreener | [Site](https://www.metascreener.net/) · [Code](https://github.com/ChaokunHong/MetaScreener) (Apache-2.0) | [2026](https://doi.org/10.5281/zenodo.20490721) | Screens abstracts and PDFs with several open models that vote, and sends doubtful papers to you | Sensitivity of 98.0% over 59 datasets, while it decided 17.6% of records on its own. The author reports that ASReview needed far less manual screening | Developers |
| metaScreener (Laval) | [Code](https://github.com/lars-ulaval/metaScreener) (MIT) | [2026](https://doi.org/10.5334/jors.730) | Desktop app that filters records with fixed rules, then with an LLM. Not related to the tool above | Agreed with a human on 83.5% and 87.1% of decisions for two exclusion criteria, but only fairly on the inclusion criterion (kappa 0.28, where 1 is full agreement) | Developers |
| PaSSER-SR | [Code](https://github.com/scpdxtest/PaSSER-SR) (MIT) | [2026](https://doi.org/10.3390/electronics15081661) | Screening platform that logs each decision to a blockchain | 100% recall and 70% precision with the best of 25 set-ups, on about 200 papers | Developers |
| PICO Portal | [Site](https://picoportal.org) | None | Hosted platform for running a systematic review with a team | Found 36.2% of the 254 relevant records after a quarter of the screening, against 37.8% for ASReview, the best of six tools ([study][six]) | Independent |
| Rayyan | [Site](https://www.rayyan.ai) | [2016](https://doi.org/10.1186/s13643-016-0384-4) | Hosted app for screening abstracts with a team | Missed 1 of 20 included studies at one threshold and none at a looser one, from 14,439 records ([study][rayyan]) | Independent |
| Research Screener | [Site](https://researchscreener.com) | [2021](https://doi.org/10.1186/s13643-021-01635-3) | Hosted tool that ranks abstracts and learns from your decisions | Reviewers could have skipped 60% to 96% of the papers in 11 reviews and still found every relevant one | Developers |
| ReviewFast | [Site](https://www.jolab.ai/reviewfast) | [2026](https://doi.org/10.64898/2026.10.09.26365173) | Ranks abstracts with a low-cost decision model and ASReview | Work saved at 95% recall rose from 0.66 with ASReview alone to 0.81 with both, on 23 held-out reviews | Developers |
| revtools | [Site](https://revtools.net) · [Code](https://github.com/mjwestgate/revtools) (no licence) | [2019](https://doi.org/10.1002/jrsm.1374) | R package that removes duplicates, groups papers by topic and helps you screen them | We found no accuracy test | Nobody yet |
| RobotAnalyst | [Site](http://www.nactem.ac.uk/robotanalyst/) | [2018](https://doi.org/10.1002/jrsm.1311) | Free web tool that groups abstracts by topic and ranks them | Missed a median 2% of relevant records over three reviews when it backed up one human, and 70% when it worked alone ([study][gates], 2019) | Independent |
| RobotSearch | [Code](https://github.com/ijmarshall/robotsearch) (GPL-3.0) | [2018](https://doi.org/10.1002/jrsm.1287) | Picks out the randomised trials from a set of search results | In the makers' test it told trials from other papers with an AUROC of 0.987, where 1 is perfect. In an independent test it missed 6.4% of 500 trials, the fewest of five tools, but wrongly kept 22.2% of 500 other papers ([study][fivetools]) | Both |
| Scoping-Systematic | [Code](https://github.com/svonte/Scoping-Systematic) (MIT) | [2026](https://doi.org/10.7759/cureus.111193) | Screens and maps abstracts with a model on your own machine | F1 of 76% to 99% on three psychiatry reviews, after the author corrected the reference lists | Developers |
| screenllm | [Code](https://github.com/s-spillias/screenllm) (custom licence) | [2026](https://doi.org/10.64898/2026.07.29.741127) | R package that ranks abstracts with several LLMs and tells you when to stop | Reached 95% recall on all ten ecology reviews after 55% of the reading on average | Developers |
| SWIFT-Active Screener | [Site](https://www.sciome.com/swift-activescreener/) | [2020](https://doi.org/10.1016/j.envint.2020.105623) | Hosted tool that ranks abstracts and estimates how many relevant ones are left | Found 95% of relevant papers after 40% of the screening on average, over 26 datasets. Agreed with human screeners on 97.9% of 4,612 references in one review ([study][swift]) | Both |
| SWIFT-Review | [Site](https://www.sciome.com/swift-review/) | [2016](https://doi.org/10.1186/s13643-016-0263-z) | Free desktop program that groups papers by topic and ranks them for screening | Beat the published scores of other tools on 11 of 15 datasets. In an independent test on sets of 500 records, it found every relevant study ([study][tmscreen]) | Both |
| Syras | [Site](https://www.syras.org) | None | Hosted app for screening abstracts with a team | We found no accuracy test | Nobody yet |
| Sysrev | [Site](https://www.sysrev.com) | [2021](https://doi.org/10.3389/frai.2021.685298) | Hosted platform for screening and extraction, with optional LLM labels | GPT-4 Turbo inside it reached 89.2% recall and 59.2% precision on 1,044 abstracts about foodborne disease ([study][sysrev]) | Developers |
| TITAN-SR | [Code](https://github.com/InvestmentMDideas/TITAN-SR) (MIT) | [2026](https://doi.org/10.1016/j.jclinepi.2026.112514) | Set of biomedical BERT models that ranks abstracts, also sold as CoreSR | Beat ASReview on 18 of 22 Cochrane reviews | Developers |

## Data extraction and risk of bias

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| AIDE | [Code](https://github.com/noah-schroeder/AIDE) (GPL-3.0) · [Web version](https://github.com/noah-schroeder/AIDE-Web) (GPL-3.0) | [2025](https://arxiv.org/abs/2501.11840) | Suggests an answer and its source for each field, and you confirm it | Agreed with human coders on 72% of fields over 112 studies | Developers |
| AlpaPICO | [Code](https://github.com/shrimonmuke0202/AlpaPICO) (GPL-3.0) | [2024](https://arxiv.org/abs/2409.09704) | Marks the population, intervention, comparator and outcome in trial abstracts | Beat supervised models on two of four datasets | Developers |
| data-element-extractor | [Package](https://pypi.org/project/data-element-extractor/) | [2026](https://doi.org/10.1200/cci-25-00386) | Python library that answers set questions about each abstract | 95.8% accuracy on 17 yes or no questions over 300 abstracts | Developers |
| Dextr | [Site](https://www.niehs.nih.gov/research/atniehs/labs/iha/projects/dextr) | [2022](https://doi.org/10.1016/j.envint.2021.107025) | US National Institute of Environmental Health Sciences tool that suggests data for a person to confirm | On 51 animal studies, people who used it reached 96.0% precision and 91.8% recall, against 95.4% and 97.0% by hand. They also took less time | Developers |
| Engauge Digitizer | [Site](https://akhuettel.github.io/engauge-digitizer/) · [Code](https://github.com/akhuettel/engauge-digitizer) (GPL-2.0) | None | Free desktop program that reads the numbers off an image of a chart | We found no accuracy test | Nobody yet |
| Extralit | [Site](https://extralit.ai) · [Code](https://github.com/Extralit/extralit) (Apache-2.0) | None | Extracts data with an LLM into fields you define, and lets a team check it | We found no accuracy test | Nobody yet |
| FIRE-Evidence | [Code](https://github.com/EvidenceXLab/FIRE-Evidence) (MIT) | [2026](https://doi.org/10.1038/s41746-026-03411-w) | Turns trial reports into structured health records (FHIR) | 94.6% correct and 94.4% complete on 26 women's health trials | Developers |
| HAWC | [Site](https://hawcproject.org) · [Code](https://github.com/shapiromatron/hawc) (custom licence) | None | Web app for health assessments of pollutants, from literature search to data extraction and charts | We found no accuracy test | Nobody yet |
| Laser AI | [Site](https://www.laser.ai) | None | Commercial platform for screening and extraction | The vendor reports that it halved the median time to extract a table, from about 22 minutes to 11 ([vendor test][laser]). We found no accuracy test, though one is [registered](https://osf.io/x6tsa) | Nobody yet |
| Meta-analysis extractor | [Code](https://github.com/halpernmoshe/Meta-analysis-extractor-agriculture) (MIT) | [2026](https://doi.org/10.64898/2026.02.17.706322) | Single agent that pulls effect sizes from tables and figures | Correlated with human extraction at 0.98 or higher over five farming meta-analyses | Developers |
| metaDigitise | [Site](https://cran.r-project.org/package=metaDigitise) · [Code](https://github.com/daniel1noble/metaDigitise) (no licence) | [2018](https://doi.org/10.1111/2041-210X.13118) | R package that reads means, errors and correlations off charts | When 14 people each read the same 14 charts, their values were 2.18% away from the true ones on average ([preprint][metadigitise]) | Developers |
| MetaMate | [Site](https://metamate.online) · [Code](https://github.com/GaoxiangLuo/OpenMetaMate) (custom licence) | [2026](https://doi.org/10.1145/3772363.3798755) | Web tool that uses an LLM to extract data for education reviews | 81% to 96% precision and 90% to 100% recall on 20 data items from 32 studies | Developers |
| OncoCITE | [Code](https://github.com/Ali-Maq/oncocite-langchain) (custom licence) | [2026](https://doi.org/10.21203/rs.3.rs-9160944/v1) | Team of agents that extracts cancer variant evidence from papers | Recovered 21 of 25 valid expert-curated items from ten myeloma papers | Developers |
| PlotDigitizer | [Site](https://plotdigitizer.com) | None | Reads the numbers off an image of a chart. The online version is free | We found no accuracy test | Nobody yet |
| QUIPS pipeline | [Code](https://github.com/SemKampman/QUIPS_Automated_ROB_Assessment) (CC0-1.0) | [2026](https://doi.org/10.64898/2026.09.09.26362643) | Rates risk of bias in prognosis studies | Agreed poorly with human ratings on 298 articles (weighted kappa 0.22, where 1 is full agreement) | Developers |
| RCT-Reviewer | [Site](https://rct-reviewer.github.io/) · [Code](https://github.com/aurumz-rgb/RCT-Reviewer) (GPL-3.0) | [2026](https://doi.org/10.64898/2026.09.08.26362546) | RobotReviewer rebuilt to run on current software | Gave the same risk of bias judgement as RobotReviewer in all 1,324 comparisons. Its trial filter reached 98.1% sensitivity and 95.1% specificity | Developers |
| ReviewAid | [Site](https://reviewaid.github.io) · [Code](https://github.com/aurumz-rgb/ReviewAid) (Apache-2.0) | [2026](https://doi.org/10.5334/jors.672) | Uses an LLM to screen full texts against your criteria and extract the data | We found no accuracy test. The makers' check on over 100 articles covered speed and software errors | Nobody yet |
| RobotReviewer | [Site](https://www.robotreviewer.net) · [Code](https://github.com/ijmarshall/robotreviewer) (GPL-3.0) | [2015](https://doi.org/10.1093/jamia/ocv044) | Rates risk of bias in trials and quotes the supporting text | In a randomised trial, reviewers who started from its ratings were no less accurate than those who did not ([study][robot]) | Developers |
| STEED | [Code](https://github.com/Ineichen-Group/Auto-STEED) (no licence) | [2024](https://doi.org/10.1371/journal.pone.0311358) | R tool that extracts study details and risk of bias items from animal studies in neuroscience | Sensitivity over 85% and specificity over 80% for most items, on 31 and 244 papers | Developers |
| SurvdigitizeR | [Site](https://pechlilab.shinyapps.io/SurvdigitizeR/) · [Code](https://github.com/Pechli-Lab/SurvdigitizeR) (custom licence) | [2024](https://doi.org/10.1186/s12874-024-02273-8) | Reads survival rates off published Kaplan-Meier curves | Average error of 0.012 on simulated curves, against 0.014 for trained researchers, where survival runs from 0 to 1 | Developers |
| WebPlotDigitizer | [Site](https://automeris.io) · [Code](https://github.com/automeris-io/WebPlotDigitizer) (AGPL-3.0) | None | Reads the numbers off an image of a chart | Two people read 3,596 points with high reliability and validity ([study][plotpoints]). In a second study, readings were 0.22% to 8.92% out for an event rate, and up to 30.35% out for a continuous outcome ([study][plotfigures]) | Independent |

## Whole systematic reviews

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| AgentSLR | [Code](https://github.com/OxRML/AgentSLR) (no licence) | [2026](https://arxiv.org/abs/2603.22327) | Screens, extracts and writes up epidemiology reviews, and tests models at each stage | No model passed an average F1 of 0.67 on data extraction. A rival team measured screening F1 of 0.65 to 0.72 ([study][pilot]) | Both |
| Buhos | [Code](https://github.com/clbustos/buhos) (BSD-3-Clause) | [2018](https://doi.org/10.1016/j.softx.2018.10.004) | Web app you host yourself, which takes a team from search to report | We found no accuracy test | Nobody yet |
| CADIMA | [Site](https://www.cadima.info) | [2018](https://doi.org/10.1186/s13750-018-0115-5) | Free web tool that takes a team through a review and records each step | We found no accuracy test | Nobody yet |
| CoLRev | [Site](https://colrev-environment.github.io/colrev/) · [Code](https://github.com/CoLRev-Environment/colrev) (MIT) | None | Runs every step of a review as files under Git, so that a team can track each change | We found no accuracy test | Nobody yet |
| JBI SUMARI | [Site](https://sumari.jbi.global) | [2019](https://doi.org/10.1097/xeb.0000000000000152) | Paid platform from JBI that supports many types of review, including qualitative ones | We found no accuracy test | Nobody yet |
| LatteReview | [Site](https://pouriarouzrokh.github.io/LatteReview/) · [Code](https://github.com/PouriaRouzrokh/LatteReview) (custom licence) | [2025](https://arxiv.org/abs/2501.05468) | Python package that runs teams of LLM agents to screen papers and extract data | Screened six review datasets with an AUC of 0.71 to 0.95, where 1 is perfect. At its most cautious setting, recall ranged from 0.5 to 1.0 | Developers |
| LitSynth | [Site](https://litsynth.ai) | None | Finds and screens biomedical papers, extracts data and drafts a cited review | In the vendor's test on 281 records it excluded none of the 9 relevant ones, but it left 82.9% for a person to check, so it missed its own target of 80% ([vendor test][litsynth]) | Developers |
| Living Systematic Review engine | [Code](https://github.com/hayden-farquhar/Living-Systematic-Review) (no licence) | [2026](https://doi.org/10.21203/rs.3.rs-9308492/v1) | Watches for new trials and updates a meta-analysis | Pooled a risk ratio of 0.94, against 0.96 in the one meta-analysis it copied. Extraction matched exactly for 4 of 7 trials | Developers |
| LLAssist | [Code](https://github.com/cyharyanto/llassist) (AGPL-3.0) | [2024](https://arxiv.org/abs/2407.13993) | Uses an LLM to pull out key points and rate each paper against your questions | We found no accuracy test. The makers tried it on up to 2,576 papers but did not compare its choices with people's | Nobody yet |
| LUMEN | [Code](https://github.com/YHHuan/LUMEN) (no licence) | [2026](https://arxiv.org/abs/2606.28362) | Team of agents that runs a meta-analysis and logs the cost | Matched the direction of effect for all 13 comparable outcomes, at $19 to $29 a review | Developers |
| MacAma | [Code](https://github.com/YilinYuan/MacAma) (MIT) | [2026](https://doi.org/10.1002/smmd.70045) | Team of agents that runs a preclinical meta-analysis | Abstract screening had 94% precision but 57% recall on one case | Developers |
| Manalyzer | [Site](https://black-yt.github.io/meta-analysis-page/) | [2025](https://arxiv.org/abs/2505.20310) | Team of agents that screens, extracts and analyses | Screening F1 of 76.8%, against 63.2% for GPT-4o on 182 papers | Developers |
| MedSR-Copilot | [Code](https://github.com/MAGIC-AI4Med/MedSR-Copilot) (Apache-2.0) | [2026](https://doi.org/10.64898/2026.07.30.26359375) | Runs a medical review along the steps of the PRISMA reporting standard | Reached the right conclusion 63.6% of the time, against 34.8% for TrialMind | Developers |
| Nested Knowledge | [Site](https://about.nested-knowledge.com) | [2025](https://doi.org/10.1002/cesm.70059) (retracted) | Commercial platform for search, screening, extraction and meta-analysis | Found 78.8% of the relevant papers on average over three reviews, and 58.6% of its annotations were right ([study][platforms]). The journal retracted the makers' paper over its own conflict of interest rules, and raised no concern about the content ([notice][nknotice]) | Independent |
| otto-SR | [Site](https://www.ottosr.com) | [2025](https://doi.org/10.1101/2025.06.13.25329541) | Screens and extracts with GPT-4.1 and o3-mini | Abstract screening sensitivity of 96.6%, against 87.3% for two humans. Extraction was 93.1% accurate, against 79.7% for humans | Developers |
| Parsifal | [Site](https://parsif.al) · [Code](https://github.com/vitorfs/parsifal) (MIT) | None | Web app for planning and running reviews, built for software engineering | We found no accuracy test | Nobody yet |
| prisma-review-tool | [Code](https://github.com/Black-Lights/prisma-review-tool) (MIT) | None | Lets an AI agent search, remove duplicates and screen, and keeps a PRISMA record of each step | We found no accuracy test | Nobody yet |
| prismAId | [Site](https://prismaid.review) · [Code](https://github.com/open-and-sustainable/prismaid) (AGPL-3.0) | [2025](https://doi.org/10.21105/joss.07616) | Tools that use an LLM to screen papers, download them and extract data, with no need to write code | We found no accuracy test | Nobody yet |
| ProfOlaf | [Code](https://github.com/sr-lab/ProfOlaf) (no licence) | [2025](https://arxiv.org/abs/2510.26750) | Follows citations out from a few papers and uses an LLM to help choose and summarise them | On the titles in one review its LLM reached 91% precision and 86% recall, against 86% and 91% for a person | Developers |
| Quicker | [Code](https://github.com/somewordstoolate/Quicker) (Apache-2.0) | [2025](https://arxiv.org/abs/2505.10282) | Goes from a clinical question to a draft recommendation | Search sensitivity of 0.59, against 0.58 for experts. Its risk of bias ratings agreed poorly with the guideline (weighted kappa 0.19) | Developers |
| ReLiS | [Site](https://relis.iro.umontreal.ca/user.html) · [Code](https://github.com/geodes-sms/relis) (GPL-3.0) | [2018](https://doi.org/10.5220/0006664405520559) | Web app that builds a custom site for each review, for a team to screen and extract data | We found no accuracy test | Nobody yet |
| Silvi | [Site](https://silvi.ai) | None | Hosted platform for screening and data extraction, with AI suggestions | We found no accuracy test | Nobody yet |
| SixSentences | [Site](https://sixsentences.com) · [Code](https://github.com/SomnaiseResearch/sixsentences) (Apache-2.0) | None | Workspace you can host yourself for searching, screening, analysis and writing. An early release | We found no accuracy test | Nobody yet |
| SLR-automation | [Code](https://github.com/GPT-Laboratory/SLR-automation) (Apache-2.0) | [2024](https://arxiv.org/abs/2403.08399) | Team of agents from research question to written review | Shown on one topic, with nothing to compare it against | Nobody yet |
| slr-helper | [Code](https://github.com/peterjhwang/slr-helper) (no licence) | [2024](https://arxiv.org/abs/2404.08680) | Fine-tunes a small model on the papers in your review | Could rebuild 8 of the 11 key findings of one published review | Developers |
| StArt | [Site](https://www.lapes.ufscar.br/resources/tools-1/start-1) | [2016](https://doi.org/10.1145/2915970.2916013) | Free desktop program that takes you through a review step by step | We found no accuracy test | Nobody yet |
| SWARM-SLR AIssistant | [Code](https://github.com/borgnetzwerk/tools) (MIT) | [2026](https://arxiv.org/abs/2603.05177) | Chat assistant that walks you through the steps of a review | 11 of 18 people said they would use it. Accuracy was not tested | Nobody yet |
| SyRF | [Site](https://syrf.org.uk) | [2021](https://doi.org/10.1136/bmjos-2020-100103) | Free platform for reviews of animal studies | We found no accuracy test | Nobody yet |
| TERA | [Site](https://tera-tools.com) · [Code for the old version](https://github.com/IEBH/SRA2) (MIT) | None | Free set of tools for searching, removing duplicates and screening. It replaced the Systematic Review Accelerator | As the older Accelerator, it caught 90% of duplicates in an independent test ([study][dedup5]). In a test co-written by its makers, its cautious setting missed 81 of 7,247 duplicates and wrongly removed 9 unique records ([study][dedup8]) | Both |
| TrialMind | [Code](https://github.com/RyanWangZf/TrialMind-SLR) (MIT) | [2024](https://arxiv.org/abs/2406.17755) | Searches, screens and extracts for clinical reviews | Search recall of 0.78 over 100 cancer reviews. A rival team found it reached the right conclusion 34.8% of the time ([study][medsr]) | Both |

## Citation chasing and checking

| Tool | Links | Paper | What it does | Evaluation | Tested by |
|---|---|---|---|---|---|
| ai-citation-auditor | [Code](https://github.com/leonjvr/ai-citation-auditor) (MIT) | [2025](https://arxiv.org/abs/2511.04683) | Claude instructions that check every reference in a document | Verified 91.7% of the references in 24 PLOS papers, with no independent labels to check that figure | Developers |
| AttriCite | [Code](https://github.com/KathCYM/AttriCite) (custom licence) | [2026](https://arxiv.org/abs/2609.14248) | Small open model that finds the paper a sentence should cite | Right 59.8% of the time on 299 cases, against 49.4% for its base model and 72.0% for the larger Gemma 4 31B | Developers |
| BibCheck | [Code](https://github.com/Inist-CNRS/web-services/tree/main/services/biblio-ref) (custom licence) | [2026](https://cnrs.hal.science/hal-05633410) | Web service from the French research agency CNRS that checks references and flags retracted ones | The makers report a macro F-score of 0.89, where 1 is perfect. An independent test found that it flagged 15 of 36 problem references, and wrongly flagged 17 of 68 good ones ([study][checkers]) | Both |
| bibliometrix | [Site](https://www.bibliometrix.org) · [Code](https://github.com/massimoaria/bibliometrix) (custom licence) | [2017](https://doi.org/10.1016/j.joi.2017.08.007) | R package and web app that maps the authors, topics and citations in a set of papers | We found no accuracy test | Nobody yet |
| BibliZap | [Site](https://biblizap.org) · [Code](https://github.com/BibliZap/BibliZap) (GPL-3.0) | [2026](https://doi.org/10.1017/rsm.2026.10079) | Follows citations over several levels in both directions and ranks the results | Raised mean sensitivity from 75% to 97% when used after a PubMed search, over 66 reviews | Developers |
| bibtex-updater | [Code](https://github.com/rpatrik96/bibtexupdater) (MIT) | [2026](https://arxiv.org/abs/2607.18360) | Checks BibTeX entries against databases and replaces preprints with published versions | Followed by Claude Sonnet 4.6, it caught 99.0% of fake references and wrongly flagged 3.7% of real ones | Developers |
| CheckIfExist | [Site](https://zabbonat.github.io/References-Validation/) · [Code](https://github.com/zabbonat/References-Validation) (MIT) | [2026](https://arxiv.org/abs/2602.15871) | Free web page that looks up each reference in Crossref, Semantic Scholar and OpenAlex | Flagged 31 of 36 problem references, and wrongly flagged 34 of 68 good ones ([study][checkers]) | Independent |
| Citation Gecko | [Site](https://citationgecko.azurewebsites.net) · [Code](https://github.com/CitationGecko/gecko-react) (no licence) | None | Finds papers that cite, or are cited by, several papers you choose | We found no accuracy test | Nobody yet |
| citationchaser | [Site](https://estech.shinyapps.io/citationchaser) · [Code](https://github.com/nealhaddaway/citationchaser) (no licence) | [2022](https://doi.org/10.1002/jrsm.1563) | R package and web app that lists the papers a set cites and is cited by | We found no accuracy test | Nobody yet |
| CiteChain | [Site](https://citechain.aliazlan.me) · [Code](https://github.com/AliAzlanDev/citechain) (AGPL-3.0) | None | Free web app that finds the papers a set cites and is cited by, from OpenAlex and Semantic Scholar | We found no accuracy test | Nobody yet |
| CiteGuard | [Code](https://github.com/KathCYM/CiteGuard) (custom licence) | [2025](https://arxiv.org/abs/2510.17853) | Agent that finds the paper a passage should cite | Right for 68.1% of 130 passages, against 69.2% for humans | Developers |
| Citely | [Site](https://citely.ai) | None | Checks references against Crossref, PubMed, arXiv and OpenAlex, and finds sources for a claim | We found no accuracy test | Nobody yet |
| CitNetExplorer | [Site](https://www.citnetexplorer.nl) | [2014](https://doi.org/10.1016/j.joi.2014.07.006) | Free desktop program that maps citation networks | We found no accuracy test | Nobody yet |
| Hallucinator | [Code](https://github.com/gianlucasb/hallucinator) (custom licence) | None | Checks the references in a PDF against Crossref, arXiv, DBLP and other databases | Flagged 30 of 36 problem references, and wrongly flagged 27 of 68 good ones ([study][checkers]) | Independent |
| HalluCiteChecker | [Code](https://github.com/yusuke1997/HalluCiteChecker) (Apache-2.0) | [2026](https://arxiv.org/abs/2604.26835) | Flags references that do not exist, offline and on a laptop | Flagged 18 of 36 problem references, and wrongly flagged 20 of 68 good ones ([study][checkers]) | Independent |
| HalRef | [Code](https://github.com/davidjurgens/hallucinated-reference-finder) (no licence) | None | Ranks the references in a PDF by how likely they are to be false. Built for papers in the ACL conference format | Flagged 27 of 36 problem references, and wrongly flagged 50 of 68 good ones ([study][checkers]) | Independent |
| LitSource | [Site](https://litsource.net) | None | Finds papers for a biomedical claim and checks reference lists against PubMed and Crossref | We found no accuracy test | Nobody yet |
| Paper Lineage | [Site](https://paperlineage.org) | None | Free site that shows what a paper built on and who built on it, and flags false or retracted references | We found no accuracy test | Nobody yet |
| Paperfetcher | [Site](https://paperfetcher.github.io) · [Code](https://github.com/paperfetcher/paperfetcher) (MIT) | [2022](https://doi.org/10.1002/jrsm.1604) | Lists every paper in the journals you choose, and follows citations in both directions | We found no accuracy test | Nobody yet |
| Publish or Perish | [Site](https://harzing.com/resources/publish-or-perish) | None | Free desktop program that collects papers and citation counts from Google Scholar and other sources | We found no accuracy test | Nobody yet |
| PyPaperRetriever | [Code](https://github.com/JosephIsaacTurner/pypaperretriever) (MIT) | [2025](https://doi.org/10.21105/joss.08135) | Downloads open-access PDFs from a DOI or PubMed ID | We found no accuracy test | Nobody yet |
| RefChecker | [Code](https://github.com/markrussinovich/refchecker) (MIT) | [2026](https://arxiv.org/abs/2607.00738) | Checks references against five databases, then has an LLM search the web for the doubtful ones | Flagged 34 of 36 problem references, and wrongly flagged 34 of 68 good ones ([study][checkers]). The maker says it has been improved since | Independent |
| SotA Lens | [Code](https://github.com/diogogithub/sota-lens) (MIT) | [2026](https://arxiv.org/abs/2605.16333) | Maps the communities in a field from its citation graph | Shown on one topic, with nothing to compare it against | Nobody yet |
| VerifyCites | [Site](https://verifycites.com/papers/) · [Code](https://github.com/szzxli/veripaper) (MIT) | None | Free browser tool that flags references it cannot find, details that do not match and retracted papers | In the maker's run on references that others had labelled, it flagged 28 of 33 problem references and 15 of 71 good ones ([maker's test][verifycites]) | Developers |
| VOSviewer | [Site](https://www.vosviewer.com) | [2010](https://doi.org/10.1007/s11192-009-0146-3) | Free desktop program that maps the citations, authors or keywords in a set of papers | We found no accuracy test | Nobody yet |

## Related lists

- [lit-review-agent-tools](https://github.com/brycewang-stanford/lit-review-agent-tools) covers open-source agents, skills and MCP servers, with the maintenance status of each
- [awesome-evidence-synthesis](https://github.com/evidencesynthesis-tools/awesome-evidence-synthesis) covers open-source tools for systematic reviews and meta-analysis, including the statistics
- [awesome-systematic-reviews](https://github.com/pawljmlo/awesome-systematic-reviews) covers guidance, reporting checklists and datasets
- [awesome-ai-research-tools](https://github.com/0x11c11e/awesome-ai-research-tools) covers AI tools for the whole of research, from finding papers to writing, data analysis and publishing
- [Awesome-Auto-Research-Tools](https://github.com/handsome-rich/Awesome-Auto-Research-Tools) covers systems that automate research, including literature synthesis, experiments and academic writing
- [Awesome-Deep-Research](https://github.com/DavidZWZ/Awesome-Deep-Research) covers general deep research agents and how they are trained

## Contributing

Open a pull request to add a tool, correct a row or add a better test.

- The tool must have a working site or public code. A paper alone is not enough
- It must do at least one step of a literature review
- Link the study behind every number, and say who ran it
- Prefer an independent test to the developers' own, and a test on several reviews to a test on one
- Add rows in alphabetical order. If you built the tool, say so in the pull request

Links were checked and results collected in December 2026.

[alfred]: https://www.alfredscholar.com/benchmarks/
[allergy]: https://doi.org/10.1002/clt2.70202
[analytics]: https://doi.org/10.3390/educsci15111488
[anara]: https://anara.com/benchmarks
[asta]: https://arxiv.org/abs/2510.21652
[bloom]: https://doi.org/10.18653/v1/2026.acl-long.1315
[canvas]: https://doi.org/10.1177/01655515221138536
[cardio]: https://doi.org/10.1093/ehjdh/ztag125
[chatpdf]: https://doi.org/10.1101/2024.02.20.24303083
[checkers]: https://arxiv.org/abs/2607.22693
[clinreviews]: https://doi.org/10.1038/s41746-025-01535-z
[copilot]: https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/introducing-multi-model-intelligence-in-researcher/4506011
[coverage]: https://doi.org/10.1016/j.jclinepi.2025.111789
[covidence]: https://doi.org/10.1016/j.imed.2025.12.006
[deakinlabs]: https://deakin.libguides.com/AI-Evaluations/google-scholar-labs-evaluation
[deakinlitmaps]: https://deakin.libguides.com/AI-Evaluations/litmaps-libray-ai-evaluation
[dedup5]: https://doi.org/10.1016/j.jclinepi.2022.10.009
[dedup8]: https://doi.org/10.1017/rsm.2026.10100
[deepsearcher]: https://github.com/zilliztech/deep-searcher/tree/master/evaluation
[deepsurvey]: https://arxiv.org/abs/2601.15307
[docter]: https://doi.org/10.5195/jmla.2025.1860
[drbench]: https://arxiv.org/abs/2506.11763
[dreval]: https://arxiv.org/abs/2601.09688
[easyslr]: https://www.ispor.org/heor-resources/presentations-database/presentation-cti/ap-summit-2026/poster-session-2-6/assessing-the-performance-of-artificial-intelligence-for-title-abstract-and-full-text-screening-in-systematic-literature-reviews
[eight]: https://doi.org/10.64898/2026.08.10.26360108
[elicit2nd]: https://doi.org/10.1002/cesm.70036
[elicit4]: https://doi.org/10.1002/cesm.70050
[eppigpt]: https://arxiv.org/abs/2405.14445
[ereading]: https://doi.org/10.47989/ir30iconf46906
[fivetools]: https://doi.org/10.1186/s12874-025-02644-9
[galenos]: https://doi.org/10.1136/bmjment-2025-301762
[gates]: https://doi.org/10.1186/s13643-019-1222-2
[glaucoma]: https://doi.org/10.2196/68592
[headache]: https://arxiv.org/abs/2606.05436
[iris]: https://doi.org/10.2196/16606
[keenious]: https://doi.org/10.47989/colis2231
[ksr]: https://arxiv.org/abs/2608.12741
[laser]: https://www.ispor.org/heor-resources/presentations-database/presentation-cti/ispor-europe-2025/poster-session-5-2/turning-the-tables-ai-halves-table-extraction-time-in-heor-systematic-reviews
[ldr]: https://huggingface.co/datasets/local-deep-research/ldr-benchmarks
[lens]: https://arxiv.org/abs/2602.11238
[litsuggest]: https://doi.org/10.1016/j.jbi.2025.104911
[litsynth]: https://litsynth.ai/benchmarks/systematic-review-screening
[live]: https://arxiv.org/abs/2510.14240
[loon]: https://doi.org/10.64898/2026.07.01.26356995
[makita]: https://doi.org/10.1016/j.ijmedinf.2026.106516
[medsr]: https://doi.org/10.64898/2026.07.30.26359375
[metadigitise]: https://doi.org/10.1101/247775
[metasyn]: https://arxiv.org/abs/2606.17041
[mining]: https://doi.org/10.1002/jrsm.1593
[miroeval]: https://arxiv.org/abs/2603.28407
[nknotice]: https://doi.org/10.1002/cesm.70086
[paperscout]: https://arxiv.org/abs/2601.10029
[pilot]: https://arxiv.org/abs/2610.21042
[platforms]: https://doi.org/10.31222/osf.io/cyu3m_v1
[plotfigures]: https://doi.org/10.1002/jrsm.1232
[plotpoints]: https://doi.org/10.1177/0145445516673998
[plume]: https://arxiv.org/abs/2611.05459
[pubreminer]: https://doi.org/10.1002/cesm.70074
[rabbit]: https://doi.org/10.1080/10511253.2025.2580981
[rapid]: https://doi.org/10.1017/rsm.2026.10118
[rayyan]: https://arxiv.org/abs/2412.15247
[rctfilter]: https://doi.org/10.1017/rsm.2025.10023
[reportbench]: https://arxiv.org/abs/2508.15804
[researchqa]: https://arxiv.org/abs/2607.11074
[robot]: https://doi.org/10.7326/m22-0092
[scholarcy]: https://doi.org/10.54855/paic.2465
[scicon]: https://arxiv.org/abs/2606.11337
[six]: https://doi.org/10.1186/s13643-026-03313-8
[surgery]: https://doi.org/10.20517/2347-9264.2024.99
[surveybench]: https://arxiv.org/abs/2510.03120
[swift]: https://doi.org/10.1371/journal.pone.0291163
[sysrev]: https://doi.org/10.64898/2026.07.04.26357263
[tmscreen]: https://doi.org/10.1016/j.jclinepi.2023.07.010
[undermind]: https://www.undermind.ai/enterprise
[useful]: https://arxiv.org/abs/2605.10125
[verifycites]: https://github.com/szzxli/veripaper/blob/main/benchmark/COMPARISON.md
[yhec]: https://www.ispor.org/heor-resources/presentations-database/presentation-cti/ispor-europe-2025/poster-session-3-2/give-us-the-tools-and-we-will-finish-the-job-how-accurate-is-ai-for-study-selection-in-systematic-reviews
