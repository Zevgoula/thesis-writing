---
author:
 - Νεκταρία Ζευγουλά
author-genitive: Νεκταρίας Ζευγουλά
author-mnr: 1089133
subject: Διπλωματική
title: Υποστήριξη διδασκαλίας με ανάπτυξη Μεγάλων Γλωσσικών Μοντέλων
title-en: Teaching support using Large Language Models
date: Φεβρουάριος 2027
place: Πάτρα
school: Πολυτεχνική Σχολή
department: Ηλεκτρολόγων Μηχανικών και Τεχνολογίας Υπολογιστών
supervisor: Χρήστος Σιντόρης, Ε.ΔΙ.Π.
commitee:
    - Κυριάκος Σγάρμπας, Αναπληρωτής Καθηγητής
    - Χρήστος Φείδας, Αναπληρωτής Καθηγητής
director: Γεώργιος Θεοδωρίδης, Αναπληρωτής Καθηγητής

abstract-el: "Η παρούσα διπλωματική εργασία πραγματεύεται τη μελέτη, τον σχεδιασμό και την ανάπτυξη μιας διαδικτυακής εκπαιδευτικής πλατφόρμας που αξιοποιεί τις δυνατότητες των Μεγάλων Γλωσσικών Μοντέλων (LLMs) για στοχευμένη υποστήριξη φοιτητών και διδασκόντων. Η σκοπιμότητα του συστήματος εδράζεται στην ανάγκη ενίσχυσης της ενεργητικής μάθησης μέσω τακτικών ερωτηματολογίων αυτοαξιολόγησης (quizzes), των οποίων η χειροκίνητη σύνταξη αποδεικνύεται εξαιρετικά χρονοβόρα για τους διδάσκοντες.\n\nΓια την αντιμετώπιση αυτού του ζητήματος, στον πυρήνα της πλατφόρμας βρίσκεται ένα αυτοματοποιημένος pipeline παραγωγής ερωτηματολογίων. Μέσω αυτού, ο διδάσκων καταγράφει τη διάλεξή του, η οποία μετατρέπεται αυτόματα σε κείμενο μέσω απομαγνητοφώνησης (speech-to-text) και συγχωνεύεται με το εξαγόμενο κείμενο καθώς και με τις περιγραφές των οπτικών στοιχείων των διαφανειών. Αξιοποιώντας αυτή την ενιαία βάση γνώσης, το σύστημα παράγει εξατομικευμένα quizzes, προσαρμοσμένα στις παραμέτρους του διδάσκοντα, συνοδευόμενα από επεξηγήσεις και παραπομπές στις πηγές του μαθήματος.\n\nΓια την υλοποίηση της πλατφόρμας αναπτύχθηκε η ιστοσελίδα UniTutor (Flask, HTML, CSS), μέσω της οποίας ο διδάσκων πραγματοποιεί την καταγραφή της διάλεξης και την υποβολή των διαφανειών. Στη συνέχεια, σε Python ενεργοποιείται το pipeline και χρησιμοποιούνται οι κατάλληλες βιβλιοθήκες και κλήσεις API (LLM) για την εξαγωγή, ενοποίηση και επεξεργασία των δεδομένων (διάλεξης και διαφανειών) για την τελική παραγωγή του ερωτηματολογίου. Το ερωτηματολόγιο ενσωματώνεται λειτουργικά στη διεπαφή της πλατφόρμας, επιτρέποντας στους φοιτητές τη συμπλήρωσή του με πρόσβαση στις επεξηγήσεις και τις πηγές του μαθήματος."

abstract-en: "This diploma thesis presents the study, design, and development of a web-based educational platform that leverages Large Language Models (LLMs) to provide targeted support for students and instructors. The motivation for the system stems from the need to foster active learning through regular self-assessment quizzes, whose manual authoring proves highly time-consuming for instructors.\n\nTo address this issue, the core of the platform is an automated quiz-generation pipeline. Through it, the instructor records a lecture, which is automatically transcribed via speech-to-text and merged with the extracted text as well as descriptions of visual slide elements. Drawing on this unified knowledge base, the system generates customized quizzes tailored to the instructor's parameters, accompanied by explanations and citations to the course sources.\n\nFor the implementation of the platform, the UniTutor website (Flask, HTML, CSS) was developed, enabling instructors to record lectures and upload slides. Subsequently, the pipeline is executed in Python using appropriate libraries and API calls (LLM) to extract, integrate and process the data (lecture and slides) for final quiz generation. The quiz is functionally integrated into the platform's interface, allowing students to complete it with access to explanations and course sources."

acknowlegements: "Θα ήθελα να εκφράσω τις θερμές μου ευχαριστίες στον επιβλέποντα καθηγητή μου, κ. Χρήστο Σιντόρη, για την ουσιαστική καθοδήγηση, τις εύστοχες επισημάνσεις και τη συνεχή διαθεσιμότητά του καθ' όλη τη διάρκεια της εκπόνησης της παρούσας διπλωματικής εργασίας.\n\nΕυχαριστώ επίσης τον κ. Ζήση Μανούσκο για την πολύτιμη βοήθειά του στην οργάνωση και την αποσαφήνιση πρακτικών ζητημάτων της εργασίας.\n\nΤέλος, θα ήθελα να ευχαριστήσω τους φίλους μου για την ενθάρρυνση και τη συνεχή υποστήριξή τους."

keywords-el:
    -
keywords-en:
    -
lang: el-GR
book: true
toc-own-page: true
toc: true
classoption:
    - twoside
titlepage: true
colorlinks: true
indent: true
header-includes:
    # - |
    #     ```{=latex}
    #     \usepackage{awesomebox}
    #     ```
    - |
        ```{=latex}
        \usepackage{cleveref}
        % pandoc-fignos: change the caption name
        \renewcommand{\figurename}{Εικόνα}
        ```
# \usepackage{caption}

pandoc-latex-environment:
    noteblock: [note]
    tipblock: [tip]
    warningblock: [warning]
    cautionblock: [caution]
    importantblock: [important]
titlepage-text-color: 0A0A0A
logo: images/uplogo.png
logo-stamp: images/logo-up-4color-stamp.jpg
signature: images/student-signature.png
listings-disable-line-numbers: false
disable-header-and-footer: false
# header-center: header-center
header-left: "\\hspace{1cm}"
header-right: "\\rightmark"
first-chapter: 1
biblatex: true
bibliography: bibliography/bibliography.bib
reference-section-title: 'Βιβλιογραφία'
mainfont: "Linux Libertine O"
CJKmainfont: Noto Serif CJK SC
sansfont: "Linux Biolinum O"
monofont: "Ubuntu Mono"
lof: true # List of figures
lot: true # List of tables
# geometry: [a4paper, bindingoffset=0mm, inner=20mm, outer=20mm, top=20mm, bottom=20mm] # See https://ctan.org/pkg/geometry for more options
fignos-cleveref: False
fignos-plus-name: Εικόνα
fignos-star-name: Εικόνα
fignos-caption-name: Εικόνα
fignos-caption-separator: period
fignos-number-by-section: False
secnos-plus-name: Ενότητα
secnos-star-name: Ενότητα
caption-labelformat: original
---