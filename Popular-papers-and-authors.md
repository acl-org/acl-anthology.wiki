## Popular Authors

    grep -vi bot ~/access_logs | grep -vi spider | grep -vi slurp | grep "GET /people/" | cut --delimiter=\" -f2 | sort | uniq -c |sort | tail |  cut --delimiter=\/ -f 3 | cut --delimiter=" " -f 1 | sort

On 141010-access_logs, generates:

    daren-ler-22530
    fabien-cromieres
    florian-domges-23990
    ka-po-chow
    ka-wai-chui-17297
    liling-tan-21001
    ole-eichhorn-26227
    pushpak-bhattacharya-22859
    rada-mihalcea-3878
    ting-liu-3926


## Popular Papers

Replace above ``people`` with ``papers``.  Generates:

    enhancing-morphological-alignment-for-translating-highly-inflected-languages
    introducing-the-ims-wroclaw-szeged-cis-entry-at-the-spmrl-2014-shared-task-reranking-and-morpho-syntax-meet-unlabeled-data
    joint-opinion-relation-detection-using-one-class-deep-neural-network
    linguistic-regularities-in-sparse-and-explicit-word-representations
    proceedings-of-the-2nd-workshop-on-continuous-vector-space-models-and-their-compositionality-cvsc
    toward-macro-insights-for-suicide-prevention-analyzing-fine-grained-distress-at-scale
    turkish-resources-for-visual-word-recognition
    using-distributional-similarity-for-lexical-expansion-in-knowledge-based-word-sense-disambiguation
    using-neural-networks-for-modeling-and-representing-natural-languages
    wikipedia-and-the-web-of-confusable-entities-experience-from-entity-linking-query-creation-for-tac-2009-knowledge-base-population