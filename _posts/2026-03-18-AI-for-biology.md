---
layout: post
title: AI for biology
---
   
As AI (that is to say, LLM-based technology, until the current trend drastically changes) continues to mature and develop, it's interesting to think about its impact on different domains beyond software engineering where it is arguably having the most visible impact. I have spent my professional career as a biologist and undeniably there have been enormous AI growth in my field. Given the pace of LLM development, this post will likely remain perpetually out of date.

I think it's useful to frame these AI developments as enhancing the capabilities of biologists rather than replacing them outright, as very well articulated in [this article from May 2026](https://www.nature.com/articles/s41746-026-02777-1). This post is mostly for my own note-keeping, and not an endorsement of any service.

### Answering biomedical questions

Since the most popular implementation of AI is chatbots, it's hardly surprising that there have been many attempts to implement AI biology expert systems. [Med-PaLM and its follow-up Med-PaLM 2](https://sites.research.google/gr/med-palm/) can answer medical questions drawn from the US Medical Licensing Exam (USMLE). [Heidi](https://www.heidihealth.com/en-us/evidence) can answer clinical questions. In a similar vein, Anthropic recently released [Claude Science](https://claude.com/product/claude-science) which integrates common research tools into a single AI workbench, following analogous offerings from Open AI and Google ([GPT-Rosalind](https://openai.com/index/introducing-gpt-rosalind/) and [Gemini for Science](https://ai.google/gemini-for-science/), respectively). In the same vein, [Paperclip](https://gxl.ai/paperclip) purports to compile and connect biomedical data across papers, databases, clinical trials, _etc_.

### Biological foundation models

Analogous to foundation large language models, there are _biological_ foundation models ("BioFM"s) trained on different biological sequences. For genomic data, Evo was trained on bacterial genomes and [Evo 2](https://github.com/arcinstitute/evo2) was trained on all domains of life. Protein structure prediction can be performed using [AlphaFold](https://alphafoldserver.com/welcome) and [ESMFold](https://esmatlas.com/), and even [Mythos](https://www.anthropic.com/claude-fable-and-mythos-5-2), though apparently whether novel structures are being created or simply recalled from training data [remains a debate](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning).

### Modeling biological processes using AI

Deep learning have been applied to H&E slides to predict mutations ([DeepPATH](https://github.com/ncoudray/DeepPATH)), molecular phenotypes ([PACpAInt](https://github.com/owkin/pacpaint)), transcriptomic levels ([HE2RNA](https://github.com/owkin/HE2RNA_code)) and patient outcomes ([MesoNet](https://pubmed.ncbi.nlm.nih.gov/31591589/)).

For histology there is the [H0-mini](https://huggingface.co/bioptimus/H0-mini) foundation model, a distillation of U-Optimus and M-Optimus. [HoVer-Net](https://github.com/vqdang/hover_net) segments histology images and classifies them.

Modeling cell surface receptors, such as [Trex](https://github.com/BorchLab/Trex) for T cells and [Ibex](https://github.com/BorchLab/Ibex) for B cells.

For designing mRNA sequences there are [mRNABERT](https://github.com/yyly6/mRNABERT), [RiboDecode](https://github.com/wangfanfff/RiboDecode) and [LinearDesign](https://github.com/LinearDesignSoftware/LinearDesign).

For protein-ligand docking there are [DiffDock](https://github.com/gcorso/DiffDock), [IsoDDE](https://www.isomorphiclabs.com/articles/the-isomorphic-labs-drug-design-engine-unlocks-a-new-frontier), [Boltz-2](https://github.com/jwohlwend/boltz), [ESMFold](https://github.com/facebookresearch/esm).
