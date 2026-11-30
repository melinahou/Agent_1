# Agent 1 Pipeline Refactoring & Architecture Documentation

Σύμφωνα με τις παρατηρήσεις και τις αξιολογήσεις, το pipeline του **Agent 1** αναδομήθηκε πλήρως. 
Παρακάτω παρατίθενται αναλυτικά οι διορθώσεις, οι αρχιτεκτονικές αλλαγές και η αντιστοίχισή τους 
ανά τμήματα του Jupyter Notebook .

---

## 1. Διαχείριση Random Failures (RNF) και Tool Wear

### Αρχικό Πρόβλημα
Οι Random Failures (RNF) δεν παρουσιάζουν σαφή προβλέψιμα μοτίβα στα διαθέσιμα δεδομένα. Παράλληλα, απαιτούνταν σωστή αξιοποίηση της φθοράς εργαλείου (Tool Wear) χωρίς περιττή βελτιστοποίηση.

### Διορθώσεις που Υλοποιήθηκαν

**1. Εξαίρεση των Random Failures**
- Οι εγγραφές RNF εξαιρούνται από την εκπαίδευση μέσω της συνάρτησης `define_target()`.
- Ο Agent 1 επικεντρώνεται στις υπόλοιπες κατηγορίες αστοχίας.
- **Σημείο στον κώδικα:** Τμήμα 3.1 — Target Definition and Failure Label Preparation.

**2. Αξιολόγηση Ανθεκτικότητας (Robustness Assessment)**
- Οι εξαιρούμενες RNF χρησιμοποιούνται σε ξεχωριστό Stress Test.
- Καταγράφονται η πιθανότητα αστοχίας, η απόφαση και η αβεβαιότητα του μοντέλου.
- **Σημείο στον κώδικα:** Τμήμα 13.2 — Random Failure Stress Test (Development Only).

**3. Διαχείριση Tool Wear**
- Το `Tool_wear_min` διατηρείται ως χαρακτηριστικό εισόδου.
- Δεν δημιουργείται το παράγωγο χαρακτηριστικό `Torque_x_Wear` στην τρέχουσα υλοποίηση.
- **Σημεία στον κώδικα:** Τμήματα 0, 1.1 και 3.1.

### Τελικό Αποτέλεσμα
Ο Agent 1 εκπαιδεύεται χωρίς τις RNF, οι οποίες εξετάζονται ξεχωριστά, ενώ το Tool Wear αξιοποιείται ως χαρακτηριστικό εισόδου.

---

## 2. Αποφυγή Διαρροής Δεδομένων (Data Leakage Prevention)

### Αρχικό Πρόβλημα
Η προεπεξεργασία ολόκληρου του dataset πριν από το Cross-Validation μπορεί να προκαλέσει Data Leakage, οδηγώντας σε υπερεκτιμημένη απόδοση του μοντέλου.

### Διορθώσεις που Υλοποιήθηκαν

**1. Δημιουργία Leakage-Safe Pipeline**
- Η προεπεξεργασία ενσωματώθηκε σε ενιαίο `ImbPipeline`.
- Χρησιμοποιείται `SimpleImputer(strategy='median')` για τη συμπλήρωση ελλιπών τιμών.
- Ο `MissingIndicatorAdder` καταγράφει την απουσία θερμοκρασιακών μετρήσεων πριν από το imputation.
- **Σημεία στον κώδικα:** Τμήματα 1.1 και 2.2.

**2. Προεπεξεργασία εντός Cross-Validation**
- Το Pipeline χρησιμοποιείται στο `GridSearchCV` και στις διαδικασίες αξιολόγησης.
- Οι μετασχηματισμοί προσαρμόζονται στα training folds και εφαρμόζονται στα αντίστοιχα validation folds.
- Χρησιμοποιείται `GroupKFold` για τον διαχωρισμό των δεδομένων ανά σύστημα.
- **Σημεία στον κώδικα:** Τμήματα 2.2, 4.2, 4.4, 5.1, 6.1–6.3 και 7.1–7.2.

### Τελικό Αποτέλεσμα
Η προεπεξεργασία πραγματοποιείται μέσα στα training folds, περιορίζοντας τον κίνδυνο Data Leakage κατά το Cross-Validation.

---

## 3. Σειρά Εκτέλεσης Feature Engineering και Συνέπεια του Pipeline

### Αρχικό Πρόβλημα
Στην αρχική υλοποίηση, το `Torque_x_Wear` είχε προστεθεί μετά το Hyperparameter Tuning και το Probability Calibration, δημιουργώντας ασυνέπεια μεταξύ των σταδίων.

### Διορθώσεις που Υλοποιήθηκαν

**1. Ενιαίο Feature Engineering**
- Δημιουργήθηκε η κοινή κλάση `FeatureEngineer`.
- Υπολογίζεται το `Temp_diff_K` από τη διαφορά θερμοκρασίας διεργασίας και περιβάλλοντος.
- Το `Torque_x_Wear` δεν περιλαμβάνεται στην τρέχουσα υλοποίηση.
- **Σημείο στον κώδικα:** Τμήμα 1.1.

**2. Συνέπεια κατά το Tuning και Calibration**
- Το Feature Engineering αποτελεί μέρος του `build_pipeline()`.
- Το ίδιο Pipeline χρησιμοποιείται κατά το Hyperparameter Tuning και το Probability Calibration.
- **Σημεία στον κώδικα:** Τμήματα 2.1–2.2, 6.1, 6.3, 7.1 και 9.3–9.4.

**3. Συνέπεια του Deployment**
- Το τελικό μοντέλο αποθηκεύεται μαζί με τα απαραίτητα στοιχεία προεπεξεργασίας.
- Πραγματοποιούνται έλεγχοι συμφωνίας των προβλέψεων μεταξύ notebook και deployment.
- **Σημεία στον κώδικα:** Τμήματα 2.4, 12.1–12.3, 15.1–15.2 και 15.4–15.7.

### Τελικό Αποτέλεσμα
Η χρήση κοινής λογικής Feature Engineering και Pipeline διατηρεί σταθερή τη διαδικασία επεξεργασίας των χαρακτηριστικών, από την εκπαίδευση έως το Deployment.

---


## 4. Βελτιστοποίηση Threshold βάσει Κόστους (Cost-Sensitive Decision Analysis)

### Αρχικό Πρόβλημα

Η χρήση του προκαθορισμένου threshold 0.5 δεν λαμβάνει υπόψη το διαφορετικό κόστος των λανθασμένων αποφάσεων σε ένα σύστημα Predictive Maintenance.

### Διορθώσεις που Υλοποιήθηκαν

- Ορίστηκε λόγος κόστους `C_FN/C_FP = 10:1`, ως παραδοχή της ανάλυσης.
- Υλοποιήθηκε η συνάρτηση `cost_curve()` για την αξιολόγηση διαφορετικών thresholds.
- Πραγματοποιήθηκε ανάλυση ευαισθησίας για διαφορετικούς λόγους κόστους.
- Το τελικό threshold επιλέχθηκε αποκλειστικά στο threshold-selection subset του development set, το οποίο περιλαμβάνει 24 Systems.
- Το τελικό threshold είναι `t_star_split = 0.08`.
- Το threshold αποθηκεύτηκε στο Deployment Package και εφαρμόστηκε χωρίς επαναπροσαρμογή κατά την τελική αξιολόγηση.

### Τελικό Αποτέλεσμα

Η δυαδική απόφαση Failure/No Failure καθορίζεται από το Cost-Sensitive Threshold 0.08.

Η απόφαση αυτή είναι ανεξάρτητη από το Conformal Prediction Set.

Κατά την τελική αξιολόγηση του παγωμένου μοντέλου καταγράφηκαν 3 False Negatives και 38 False Positives, με συνολικό κόστος:

`Total Cost = 10 × 3 + 1 × 38 = 68`

Το κανονικοποιημένο κόστος ανά 1.000 παρατηρήσεις είναι 34.2569.

Το test set είχε εκτεθεί σε προηγούμενες revisions και δεν αποτελεί πλήρως ανεξάρτητο σύνολο επικύρωσης.

### Σημεία στον Κώδικα

- §8.1–8.3 — Cost-Sensitive Threshold Analysis.
- §9.3 — Group-Disjoint Development Subsets.
- §10.1 — Final Cost Threshold Selection.
- §12.1 — Final Model Packaging.
- §12.3 — Deployment Decision Logic.
- §17.1–17.3 — Frozen Model Test Evaluation.

---


## 5. Mondrian Conformal Prediction και Ποσοτικοποίηση Αβεβαιότητας

### Αρχικό Πρόβλημα

Η πιθανότητα αστοχίας δεν αρκεί από μόνη της για την ποσοτικοποίηση της αβεβαιότητας μιας πρόβλεψης.

Επιπλέον, η προηγούμενη χρήση Isotonic Calibration οδηγούσε σε εκφυλισμένο conformal quantile για την κλάση Healthy (`qhat_0 = 0`).

### Διορθώσεις που Υλοποιήθηκαν

- Εφαρμόστηκε Class-Conditional Mondrian Conformal Prediction με `alpha = 0.10` ανά κλάση.
- Συγκρίθηκαν οι μέθοδοι Raw, Randomized και Sigmoid Mondrian Conformal.
- Η σύγκριση πραγματοποιήθηκε αποκλειστικά στο development set, μέσω πέντε group-disjoint επαναλήψεων.
- Επιλέχθηκε το Raw Mondrian Conformal, χωρίς εξωτερική βαθμονόμηση των πιθανοτήτων.
- Χρησιμοποιήθηκε ξεχωριστό Conformal Calibration Set αποτελούμενο από 24 Systems.
- Διαχωρίστηκε η δυαδική απόφαση βάσει κόστους από το Conformal Prediction Set.

### Συγκριτικά Αποτελέσματα στο Development Set

| Metric | Raw | Randomized | Sigmoid |
| --- | ---: | ---: | ---: |
| Overall Coverage | 90.27% | 90.12% | 90.32% |
| Class 0 Coverage | 90.25% | 90.13% | 90.31% |
| Class 1 Coverage | 90.24% | 88.90% | 90.00% |
| Mean Prediction Set Size | 0.9178 | 0.9146 | 0.9183 |
| Singleton Rate | 91.78% | 91.46% | 91.83% |
| Empty Set Rate | 8.22% | 8.54% | 8.17% |
| Ambiguous Set Rate | 0.00% | 0.00% | 0.00% |

Τα αποτελέσματα αποτελούν μέσες τιμές πέντε επαναλήψεων.

Η επιλογή Raw Mondrian βασίστηκε στην εμπειρική κάλυψη ανά κλάση και στη συγκριτική αξιολόγηση των πιθανοτήτων του §7.2, χωρίς να υποστηρίζεται αποδεδειγμένη στατιστική υπεροχή.

### Τελικά Conformal Quantiles

- `qhat_0 = 0.0008562469156458974`
- `qhat_1 = 0.8118537664413452`
- `alpha = 0.10`

Εφόσον `qhat_0 + qhat_1 < 1`, οι περιοχές αποδοχής των δύο κλάσεων δεν επικαλύπτονται.

Συνεπώς, δεν είναι δυνατόν να προκύψει Ambiguous Prediction Set με την τελική διαμόρφωση του μοντέλου.

### Prediction Sets και Uncertainty Status

| Failure Probability (p) | Prediction Set | Binary Decision |
| --- | --- | --- |
| p ≤ 0.00085625 | {NO FAILURE} | NO FAILURE |
| 0.00085625 < p < 0.08 | Empty Set | NO FAILURE |
| 0.08 ≤ p < 0.18814623 | Empty Set | FAILURE |
| p ≥ 0.18814623 | {FAILURE} | FAILURE |

Τα όρια παρουσιάζονται στρογγυλοποιημένα.

Οι καταστάσεις αβεβαιότητας του deployment είναι:

- `HEALTHY`: Prediction Set που περιλαμβάνει μόνο την κλάση NO FAILURE.
- `FAILURE`: Prediction Set που περιλαμβάνει μόνο την κλάση FAILURE.
- `REVIEW_REQUIRED`: Κενό Prediction Set.
- `UNCERTAIN`: Prediction Set που περιλαμβάνει και τις δύο κλάσεις. Η περίπτωση αυτή δεν μπορεί να εμφανιστεί με τα τελικά conformal quantiles.

### Τελικά Αποτελέσματα στο Test Set

| Metric | Estimate | 95% Cluster Bootstrap CI |
| --- | ---: | --- |
| Overall Coverage | 86.60% | [82.52%, 89.95%] |
| Class 0 Coverage | 86.51% | [82.21%, 90.02%] |
| Class 1 Coverage | 89.47% | [80.00%, 96.05%] |
| REVIEW_REQUIRED Rate | 12.09% | [8.81%, 16.04%] |

Επιπλέον:

- Singleton Rate: 87.91%.
- Empty Set Rate: 12.09%.
- Ambiguous Set Rate: 0.00%.

Η παρατηρούμενη κάλυψη βρίσκεται κάτω από τον ονομαστικό στόχο του 90%.

Τα αποτελέσματα αναφέρονται χωρίς μεταγενέστερη προσαρμογή του μοντέλου ή των conformal quantiles.

Το test set είχε εκτεθεί σε προηγούμενες revisions και δεν αποτελεί πλήρως ανεξάρτητο σύνολο επικύρωσης.

### REVIEW_REQUIRED και Μελλοντική Διαχείριση από τον Agent 3

Το Empty Prediction Set αποτελεί τη ζώνη αβεβαιότητας στην οποία καμία από τις δύο κλάσεις δεν ικανοποιεί το αντίστοιχο conformal κριτήριο.

Το μέσο ποσοστό Empty Sets στο development set ήταν 8.22%, ενώ στην τελική αξιολόγηση ήταν 12.09%.

Το τελευταίο αντιστοιχεί σε περίπου 121 περιπτώσεις προς έλεγχο ανά 1.000 παρατηρήσεις.

Ο μελλοντικός Agent 3 θα πρέπει να λαμβάνει υπόψη τον πρόσθετο φόρτο ελέγχων και το αντίστοιχο λειτουργικό κόστος.

Ο μηχανισμός διαχείρισης αυτών των περιπτώσεων δεν έχει ακόμη υλοποιηθεί.

Το `send_to_agent2` εξακολουθεί να καθορίζεται αποκλειστικά από το Cost-Sensitive Threshold.

### Τελικό Αποτέλεσμα

Ο Agent 1 επιστρέφει πιθανότητα αστοχίας χωρίς εξωτερική βαθμονόμηση, δυαδική απόφαση βάσει κόστους και Mondrian Conformal Prediction Set.

Η ονομαστική κάλυψη είναι 90% ανά κλάση, υπό τις απαιτούμενες στατιστικές προϋποθέσεις. Η επίτευξη αυτού του επιπέδου κάλυψης σε νέα Systems δεν έχει επιβεβαιωθεί εμπειρικά.

### Σημεία στον Κώδικα

- §7.2 — Probability Calibration Comparison.
- §9.1–9.3E — Mondrian Conformal Method Comparison.
- §9.3F–9.3G — Prediction Set Interpretation and Review Policy.
- §9.4 — Final Model and Conformal Quantiles.
- §12.3 — Deployment Prediction and Uncertainty Logic.
- §15.5 — Prediction Set Consistency Verification.
- §17.2–17.4 — Final Test Evaluation and Cluster Bootstrap.

---


## 6. Διαχείριση Ελλιπών Δεδομένων (Missing Data Handling)

### Αρχικό Πρόβλημα

Η συμπλήρωση ελλιπών τιμών (Imputation) μπορεί να αποκρύψει την πληροφορία ότι μια μέτρηση αισθητήρα απουσίαζε αρχικά.

Απαιτούνταν επομένως η διατήρηση αυτής της πληροφορίας και η ενσωμάτωση της διαδικασίας στο Pipeline.

### Διορθώσεις που Υλοποιήθηκαν

**1. Προσθήκη Missing Indicators**
- Δημιουργήθηκε η κλάση `MissingIndicatorAdder`.
- Προστίθενται οι δυαδικές μεταβλητές `Air_temperature_K_isnan` και `Process_temperature_K_isnan`.
- Οι δείκτες υπολογίζονται πριν από τη συμπλήρωση των ελλιπών τιμών.
- **Σημείο στον κώδικα:** Τμήμα 1.1 — Shared Components.

**2. Διαχείριση Missing Values**
- Χρησιμοποιείται `SimpleImputer(strategy='median')` για τη συμπλήρωση των ελλιπών τιμών.
- Ο Imputer ενσωματώνεται στο `ImbPipeline`, ώστε να προσαρμόζεται στα δεδομένα εκπαίδευσης.
- **Σημείο στον κώδικα:** Τμήμα 2.2 — Leakage-Safe Pipeline Construction.

**3. Έλεγχος Προεπεξεργασίας**
- Δημιουργήθηκαν δοκιμαστικά δεδομένα με ελλιπείς θερμοκρασιακές μετρήσεις.
- Περιλαμβάνονται έλεγχοι για τη σωστή δημιουργία των Missing Indicators, τη συμπλήρωση των τιμών και την παραγωγή του `Temp_diff_K`.
- **Σημείο στον κώδικα:** Τμήμα 2.3 — Pipeline Transformation Verification.

### Τελικό Αποτέλεσμα

Το Pipeline διατηρεί την πληροφορία απουσίας θερμοκρασιακών μετρήσεων μέσω των Missing Indicators και διαχειρίζεται τις ελλιπείς τιμές με Median Imputation.

---

## 7. Ομαδοποίηση Δεδομένων και Αξιολόγηση (GroupKFold)

### Αρχικό Πρόβλημα

Ο τυχαίος διαχωρισμός των δεδομένων μπορεί να τοποθετήσει παρατηρήσεις του ίδιου συστήματος τόσο στο Training όσο και στο Validation Set, δημιουργώντας κίνδυνο Data Leakage και υπερεκτίμησης της απόδοσης.

### Διορθώσεις που Υλοποιήθηκαν

**1. Εφαρμογή GroupKFold**
- Χρησιμοποιήθηκε `GroupKFold` με ομαδοποίηση βάσει της μεταβλητής `System`.
- Οι παρατηρήσεις κάθε συστήματος διατηρούνται στο ίδιο fold, χωρίς επικάλυψη μεταξύ Training και Validation.
- **Σημεία στον κώδικα:** Τμήματα 3.1, 3.2 και 4.2.

**2. Ενσωμάτωση στην Αξιολόγηση**
- Το `GroupKFold` χρησιμοποιείται στη σύγκριση μοντέλων και στρατηγικών Class Imbalance.
- Εφαρμόζεται επίσης στο Nested Cross-Validation και στο Hyperparameter Tuning.
- Περιλαμβάνονται έλεγχοι που επιβεβαιώνουν ότι τα Training και Validation Groups δεν επικαλύπτονται.
- **Σημεία στον κώδικα:** Τμήματα 4.2, 4.4, 5.1, 6.1–6.3, 7.1 και 9.3.

### Τελικό Αποτέλεσμα

Η αξιολόγηση πραγματοποιείται με διαχωρισμό ανά σύστημα, περιορίζοντας τον κίνδυνο διαρροής πληροφοριών μεταξύ διαφορετικών folds.

Η διαδικασία επιτρέπει την εκτίμηση της απόδοσης του μοντέλου σε συστήματα που δεν περιλαμβάνονται στο αντίστοιχο Training Fold.

---


## 8. Στατιστική Αξιολόγηση (Bootstrap Confidence Intervals)

### Αρχικό Πρόβλημα

Η αξιολόγηση του μοντέλου μόνο με μεμονωμένες τιμές μετρικών δεν αποτυπώνει τη στατιστική μεταβλητότητα των αποτελεσμάτων.

Επιπλέον, οι παρατηρήσεις που προέρχονται από το ίδιο System δεν μπορούν να αντιμετωπίζονται ως ανεξάρτητες.

### Διορθώσεις που Υλοποιήθηκαν

**1. Exploratory Bootstrap**

- Υλοποιήθηκε η συνάρτηση `bootstrap_evaluation()`.
- Πραγματοποιούνται 500 επαναδειγματοληψίες.
- Εξετάζεται η μεταβλητότητα του Cost-Sensitive Threshold και των βασικών μετρικών ταξινόμησης.
- Η ανάλυση έχει διερευνητικό χαρακτήρα και πραγματοποιείται στο development set.

Σημείο στον κώδικα: §8.5.

**2. Development Cluster Bootstrap**

- Πραγματοποιήθηκαν 2.000 επαναδειγματοληψίες ανά System.
- Χρησιμοποιήθηκαν τα 24 Systems του threshold-selection subset.
- Το τελικό threshold παρέμεινε σταθερό στο 0.08.
- Και οι 2.000 επαναδειγματοληψίες ήταν έγκυρες.

Τα αποτελέσματα έχουν περιγραφικό χαρακτήρα, καθώς η επιλογή του threshold και η αξιολόγηση πραγματοποιούνται στο ίδιο subset.

Σημεία στον κώδικα: §10.1–10.2.

**3. Final Test Cluster Bootstrap**

- Χρησιμοποιήθηκαν οι αποθηκευμένες προβλέψεις του παγωμένου μοντέλου από το §17.2.
- Πραγματοποιήθηκαν 2.000 επαναδειγματοληψίες ολόκληρων Systems με επανάθεση.
- Το test set περιλαμβάνει 24 Systems και 1.985 παρατηρήσεις.
- Υπολογίστηκαν διαστήματα εμπιστοσύνης για Precision, Recall, Total Cost, Cost per 1000, Overall Coverage, Class-Specific Coverage και REVIEW_REQUIRED Rate.
- Και οι 2.000 επαναδειγματοληψίες ήταν έγκυρες.
- Δεν πραγματοποιήθηκε νέα εκτέλεση του μοντέλου ή προσαρμογή των παραμέτρων του.

Σημεία στον κώδικα: §17.2–17.3.

### Υπολογισμός Διαστημάτων Εμπιστοσύνης

Χρησιμοποιείται η μέθοδος Bootstrap Percentile για τον υπολογισμό διαστημάτων εμπιστοσύνης 95%, βάσει των εκατοστημορίων 2.5% και 97.5%.

### Τελικό Αποτέλεσμα

Η στατιστική αξιολόγηση διαχωρίζει πλέον τη διερευνητική ανάλυση, την περιγραφική αξιολόγηση στο development set και την τελική αξιολόγηση του παγωμένου μοντέλου στο test set.

Το Cluster Bootstrap διατηρεί την ομαδοποίηση των παρατηρήσεων ανά System.

Τα διαστήματα εμπιστοσύνης αποτυπώνουν τη δειγματοληπτική μεταβλητότητα υπό το συγκεκριμένο μοντέλο, χωρίς να αναιρούν τον περιορισμό της προηγούμενης έκθεσης του test set.

Τα αναλυτικά αριθμητικά αποτελέσματα παρουσιάζονται στην Ενότητα 11.

---


## 9. Διαχείριση Class Imbalance και Probability Calibration

### Αρχικό Πρόβλημα

Η ανισορροπία μεταξύ των κλάσεων Failure και No Failure απαιτούσε σύγκριση διαφορετικών στρατηγικών εκπαίδευσης.

Παράλληλα, απαιτούνταν τεκμηριωμένη επιλογή του τελικού μοντέλου βάσει του κόστους λανθασμένων αποφάσεων και αξιολόγηση της ποιότητας των πιθανοτήτων αστοχίας.

### 9.1 Σύγκριση Στρατηγικών Class Imbalance

Συγκρίθηκαν τρεις στρατηγικές:

- Plain XGBoost.
- Weighted XGBoost.
- XGBoost με SMOTE.

Η αξιολόγηση πραγματοποιήθηκε αποκλειστικά στο development set, χρησιμοποιώντας GroupKFold με ομαδοποίηση ανά System.

| Strategy | Precision | Recall | F1 | ROC-AUC | Average Precision |
| --- | ---: | ---: | ---: | ---: | ---: |
| Plain XGBoost | 0.8671 | 0.8402 | 0.8527 | 0.9929 | 0.9037 |
| Weighted XGBoost | 0.7759 | 0.8923 | 0.8291 | 0.9916 | 0.9094 |
| XGBoost + SMOTE | 0.7134 | 0.8977 | 0.7937 | 0.9918 | 0.9130 |

Το Plain XGBoost παρουσίασε το υψηλότερο Precision, F1-Score και ROC-AUC, ενώ το XGBoost με SMOTE παρουσίασε το υψηλότερο Recall και Average Precision.

Η τελική επιλογή του μοντέλου δεν βασίστηκε αποκλειστικά στις παραπάνω μετρικές.

### 9.2 Cost-Sensitive Model Comparison

Πραγματοποιήθηκε συγκριτική αξιολόγηση Plain και Weighted XGBoost σε πέντε διαφορετικούς group-disjoint διαχωρισμούς του development set.

Η αξιολόγηση πραγματοποιήθηκε μετά από Sigmoid Calibration και επιλογή Cost-Sensitive Threshold, με λόγο κόστους `C_FN/C_FP = 10:1`.

| Metric | Plain XGBoost | Weighted XGBoost |
| --- | ---: | ---: |
| Mean Recall | 0.9480 | 0.9513 |
| Mean Precision | 0.5460 | 0.5087 |
| Mean Cost per 1000 | 48.9377 | 53.0779 |
| Std Cost per 1000 | 12.1835 | 10.4588 |
| Mean Brier Score | 0.0086 | 0.0086 |
| Mean False Negatives | 2.4 | 2.2 |
| Mean False Positives | 41.0 | 48.4 |

Το Plain XGBoost παρουσίασε περίπου 7.8% χαμηλότερο μέσο κόστος, διατηρώντας παρόμοιο Recall.

Επιπλέον, παρουσίασε χαμηλότερο κόστος στις τέσσερις από τις πέντε επαναλήψεις.

Με βάση αυτά τα εμπειρικά αποτελέσματα επιλέχθηκε το Plain XGBoost (`scale_pos_weight = 1.0`).

Η επιλογή δεν παρουσιάζεται ως αποδεδειγμένη στατιστική υπεροχή.

### 9.3 Probability Calibration Comparison

Συγκρίθηκαν τρεις προσεγγίσεις:

- Uncalibrated probabilities.
- Sigmoid Calibration.
- Isotonic Calibration.

Η αξιολόγηση πραγματοποιήθηκε αποκλειστικά στο development set με group-safe διαδικασία.

| Method | Brier Score | ECE |
| --- | ---: | ---: |
| Uncalibrated | 0.0074 | 0.0035 |
| Sigmoid | 0.0077 | 0.0033 |
| Isotonic | 0.0077 | 0.0025 |

Η επιλογή πραγματοποιήθηκε με πρωτεύον κριτήριο το Brier Score και δευτερεύον κριτήριο το Expected Calibration Error (ECE).

Οι Uncalibrated probabilities παρουσίασαν το χαμηλότερο Brier Score, ενώ η Isotonic Calibration παρουσίασε το χαμηλότερο ECE.

Επιλέχθηκε η χρήση Uncalibrated probabilities, σύμφωνα με το προκαθορισμένο κριτήριο επιλογής του §7.2.

Οι ακριβείς τιμές της επιλεγμένης μεθόδου είναι:

- Brier Score: 0.0073681478190974195.
- ECE: 0.003474379093224933.

Η επιλογή Raw probabilities για το τελικό μοντέλο είναι διαφορετικό στάδιο από τη συγκριτική αξιολόγηση Plain και Weighted XGBoost του §4.7, στην οποία χρησιμοποιήθηκε Sigmoid Calibration και για τα δύο μοντέλα.

### Τελικό Αποτέλεσμα

Η τελική διαμόρφωση του Agent 1 είναι:

| Parameter | Selected Configuration |
| --- | --- |
| Classifier | Plain XGBoost |
| Scale Pos Weight | 1.0 |
| SMOTE | No |
| Probability Calibration | None (Raw) |
| Conformal Method | Raw Mondrian |
| Conformal Alpha | 0.10 |
| Cost-Sensitive Threshold | 0.08 |
| Cost Ratio (FN:FP) | 10:1 |

Η αντιμετώπιση του διαφορετικού κόστους των λανθασμένων αποφάσεων πραγματοποιείται μέσω του Cost-Sensitive Threshold και όχι μέσω της χρήσης class weighting στο τελικό μοντέλο.

Όλες οι παραπάνω μεθοδολογικές επιλογές πραγματοποιήθηκαν στο development set.

Το τελικό μοντέλο παρέμεινε αμετάβλητο κατά την τελική αξιολόγηση του §17.

### Σημεία στον Κώδικα

- §4.4 — Class Imbalance Strategy Comparison.
- §4.5–4.7 — Development-Only Cost Comparison.
- §7.1–7.2 — Probability Calibration Comparison.
- §9.3–9.4 — Final Raw Mondrian Model.
- §10.1 — Final Cost-Sensitive Threshold.
- §12.1 — Final Model Packaging.
- §17.1–17.4 — Frozen Model Test Evaluation.

---



## 10. Standalone Inference και Automated Deployment Regression Testing

### Αρχικό Πρόβλημα

Η ύπαρξη δοκιμαστικού κώδικα εκτός του `if __name__ == "__main__":` μπορούσε να προκαλέσει ανεπιθύμητη εκτέλεση προβλέψεων κατά την εισαγωγή του Agent 1.

Επιπλέον, απαιτούνταν η αποφυγή προσωρινών λύσεων, όπως η ανάθεση `__main__.engineer_features`, για τη φόρτωση του αποθηκευμένου μοντέλου.

Το αρχικό Smoke Test δεν επιβεβαίωνε πλήρως τη συνέπεια των προβλέψεων μεταξύ Notebook και Deployment.

### 10.1 Standalone Inference

- Το `predict.py` περιλαμβάνει την κλάση `Agent1FailureDetector` και τη συνάρτηση `predict_failure()`.
- Το αποθηκευμένο μοντέλο φορτώνεται μέσω `joblib.load()`.
- Οι απαραίτητες κοινές κλάσεις εισάγονται από το `agent1_components.py`.
- Δεν χρησιμοποιείται η προσωρινή ανάθεση `__main__.engineer_features`.
- Η εισαγωγή του module δεν προκαλεί αυτόματη εκτέλεση προβλέψεων.
- Η συνάρτηση `predict_failure()` επαναχρησιμοποιεί το ήδη φορτωμένο μοντέλο μέσω lazy initialization.

### 10.2 Input Validation

Προστέθηκαν έλεγχοι εγκυρότητας των δεδομένων εισόδου:

- Αποδοχή Machine Type ως L, M, H ή αντίστοιχη αριθμητική τιμή 0, 1, 2.
- Έλεγχος αριθμητικών τιμών των αισθητήρων.
- Διαχείριση ελλιπών μετρήσεων μέσω του αποθηκευμένου preprocessing pipeline.
- Απόρριψη μη έγκυρων τύπων δεδομένων.
- Απόρριψη άπειρων αριθμητικών τιμών.
- Απόρριψη παρατηρήσεων στις οποίες απουσιάζουν όλες οι μετρήσεις αισθητήρων.

Οι έλεγχοι αφορούν την εγκυρότητα της μορφής των δεδομένων και όχι την επιβεβαίωση φυσικών ορίων λειτουργίας των αισθητήρων.

### 10.3 Agent 1 Output Interface

Η συνάρτηση `predict_failure()` επιστρέφει επτά πεδία:

| Output | Description |
| --- | --- |
| `failure_probability` | Raw πιθανότητα αστοχίας |
| `prediction` | Δυαδική απόφαση Failure/No Failure |
| `threshold` | Cost-Sensitive Threshold |
| `prediction_set` | Mondrian Conformal Prediction Set |
| `uncertainty_status` | Κατάσταση αβεβαιότητας |
| `send_to_agent2` | Boolean routing flag προς τον Agent 2 |
| `conformal_alpha` | Conformal significance level |

Το `send_to_agent2` αποτελεί ένδειξη δρομολόγησης και όχι πραγματική εκτέλεση του Agent 2.

### 10.4 Reference Case Generation

Δημιουργήθηκε το αρχείο `reference_cases.json` με 100 περιπτώσεις από το test set μετά την οριστικοποίηση του μοντέλου.

Περιλαμβάνονται:

- Υγιείς παρατηρήσεις.
- Παρατηρήσεις αστοχίας.
- Περιπτώσεις κοντά στο Cost-Sensitive Threshold.
- Περιπτώσεις με ελλιπείς μετρήσεις.

Για κάθε περίπτωση αποθηκεύονται τα δεδομένα εισόδου και οι αναμενόμενες έξοδοι του μοντέλου.

Οι περιπτώσεις αυτές χρησιμοποιούνται για ελέγχους συνέπειας του deployment και όχι για επιλογή ή βελτιστοποίηση του μοντέλου.

### 10.5 Automated Regression Test

Το `test_agent1.py` συγκρίνει τις εξόδους του `predict_failure()` με τις αποθηκευμένες αναμενόμενες τιμές του `reference_cases.json`.

Ελέγχονται και τα επτά πεδία εξόδου.

Για τη Failure Probability χρησιμοποιείται απόλυτη αριθμητική ανοχή `1e-6`, ενώ για τα υπόλοιπα πεδία απαιτείται ακριβής συμφωνία.

Σε περίπτωση ασυμφωνίας, εμφανίζεται η περίπτωση που απέτυχε και η εκτέλεση τερματίζεται με `sys.exit(1)`.

### 10.6 Intentional Regression Failure Test

Για να επιβεβαιωθεί ότι το Regression Test μπορεί να εντοπίσει πραγματική ασυνέπεια:

- Το threshold τροποποιήθηκε προσωρινά από 0.08 σε 0.99.
- Το Regression Test εντόπισε ασυμφωνία στην πρώτη περίπτωση.
- Η εκτέλεση επέστρεψε Exit Code 1.
- Το αρχικό αποθηκευμένο μοντέλο επαναφέρθηκε.
- Το Regression Test εκτελέστηκε ξανά επιτυχώς.

Ο έλεγχος πραγματοποιήθηκε πριν από την τελική αξιολόγηση του παγωμένου μοντέλου.

### Αποτελέσματα Ελέγχων

| Test | Result |
| --- | --- |
| Reference Cases | 100/100 PASS |
| Intentional Threshold Error | DETECTED |
| Intentional Failure Exit Code | 1 |
| Restored Model Verification | 100/100 PASS |
| Successful Regression Test Exit Code | 0 |
| Machine Type Compatibility | PASS |
| Input Validation | PASS |

### 10.7 Frozen Model Integrity

Κατά την τελική αξιολόγηση του §17 πραγματοποιήθηκε έλεγχος του SHA-256 fingerprint του αποθηκευμένου μοντέλου πριν και μετά την αξιολόγηση.

Επιβεβαιώθηκε ότι το serialized model παρέμεινε αμετάβλητο.

Δεν πραγματοποιήθηκε retraining, αλλαγή threshold ή προσαρμογή των conformal quantiles.

### Τελικό Αποτέλεσμα

Ο Agent 1 διαθέτει αυτόνομη διεπαφή πρόβλεψης, κοινό module προεπεξεργασίας, αποθηκευμένο μοντέλο και αυτοματοποιημένο Regression Test.

Οι έλεγχοι επιβεβαιώνουν τη συνέπεια της λειτουργίας του deployment και όχι την ανεξάρτητη προβλεπτική απόδοση του μοντέλου.

### Σημεία στον Κώδικα

- §12.1 — Final Model Packaging and Reference Cases.
- §12.3 — Standalone Inference Interface.
- §12.4–12.5 — Interface and Import Verification.
- §14.1–14.3 — Automated Regression Test and Dependencies.
- §15.1–15.8 — Deployment Consistency Verification.
- §16.1 — Final Deployment Package Export.
- §17.1–17.3 — Frozen Model Integrity Verification.

---



## 11. Final Model Evaluation και Cluster Bootstrap Confidence Intervals

### Αρχικό Πρόβλημα

Η προηγούμενη αξιολόγηση του Agent 1 βασιζόταν σε διαφορετική διαμόρφωση του μοντέλου και διαφορετικό Cost-Sensitive Threshold.

Επιπλέον, απαιτούνταν σαφής διαχωρισμός μεταξύ των αποτελεσμάτων επιλογής του threshold και της τελικής αξιολόγησης του παγωμένου μοντέλου.

### 11.1 Development Threshold-Selection Evaluation

Το τελικό Cost-Sensitive Threshold επιλέχθηκε αποκλειστικά στο threshold-selection subset του development set.

- Systems: 24.
- Observations: 2038.
- Threshold: 0.08.
- Cost Ratio (FN:FP): 10:1.
- Cluster Bootstrap Replicates: 2000.
- Confidence Level: 95%.

#### Confusion Matrix

| Metric | Count |
| --- | ---: |
| True Negatives | 1917 |
| False Positives | 48 |
| False Negatives | 2 |
| True Positives | 71 |

Total Cost: 68.

#### Development Results

| Metric | Estimate | 95% Cluster Bootstrap CI |
| --- | ---: | --- |
| Precision | 0.5966 | [0.4444, 0.7255] |
| Recall | 0.9726 | [0.9206, 1.0000] |
| F1-Score | 0.7396 | [0.6052, 0.8345] |
| ROC-AUC | 0.9959 | [0.9925, 0.9982] |
| Average Precision | 0.9315 | [0.8563, 0.9713] |

Τα παραπάνω αποτελέσματα έχουν περιγραφικό χαρακτήρα, καθώς η επιλογή του threshold και η αξιολόγηση πραγματοποιούνται στο ίδιο subset.

Δεν αποτελούν ανεξάρτητη εκτίμηση της προβλεπτικής απόδοσης του τελικού μοντέλου.

### 11.2 Final Frozen Model Test Evaluation

Στο πλαίσιο της Revision #5 πραγματοποιήθηκε τελική αξιολόγηση του ήδη αποθηκευμένου Deployment Package.

Η αξιολόγηση πραγματοποιήθηκε με το `Agent1FailureDetector`, χρησιμοποιώντας την ίδια διεπαφή πρόβλεψης που παρέχεται στο `predict.py`.

#### Evaluation Configuration

| Parameter | Value |
| --- | --- |
| Test Systems | 24 |
| Test Observations | 1985 |
| Overlapping Development/Test Systems | 0 |
| Classifier | Plain XGBoost |
| Probability Calibration | None (Raw) |
| Conformal Method | Raw Mondrian |
| Conformal Alpha | 0.10 |
| Fixed Threshold | 0.08 |
| Cost Ratio (FN:FP) | 10:1 |
| Historical Test Exposure | YES |

Δεν πραγματοποιήθηκε retraining, hyperparameter tuning, probability calibration, threshold optimization ή προσαρμογή των conformal quantiles.

#### Final Test Confusion Matrix

| Metric | Count |
| --- | ---: |
| True Negatives | 1890 |
| False Positives | 38 |
| False Negatives | 3 |
| True Positives | 54 |

Ο Agent 1 ανίχνευσε 54 από τις 57 πραγματικές παρατηρήσεις αστοχίας.

#### Final Test Results

| Metric | Estimate | 95% Cluster Bootstrap CI |
| --- | ---: | --- |
| Precision | 0.5870 | [0.4545, 0.7143] |
| Recall | 0.9474 | [0.8793, 1.0000] |
| Total Cost | 68.0000 | [34.0000, 109.0000] |
| Cost per 1000 | 34.2569 | [17.0980, 54.0297] |
| Overall Coverage | 0.8660 | [0.8252, 0.8995] |
| Class 0 Coverage | 0.8651 | [0.8221, 0.9002] |
| Class 1 Coverage | 0.8947 | [0.8000, 0.9605] |
| REVIEW_REQUIRED Rate | 0.1209 | [0.0881, 0.1604] |

#### Prediction Set Distribution

| Metric | Result |
| --- | ---: |
| Singleton Rate | 87.91% |
| Empty Set Rate | 12.09% |
| Ambiguous Set Rate | 0.00% |

### 11.3 Test Cluster Bootstrap Methodology

- Πραγματοποιήθηκαν 2000 επαναδειγματοληψίες ολόκληρων Systems με επανάθεση.
- Χρησιμοποιήθηκε σταθερό random seed 42.
- Υπολογίστηκαν Bootstrap Percentile Confidence Intervals 95%.
- Και οι 2000 επαναδειγματοληψίες ήταν έγκυρες για όλες τις αναφερόμενες μετρικές.
- Δεν πραγματοποιήθηκε νέα εκτέλεση του μοντέλου κατά το Bootstrap.
- Χρησιμοποιήθηκαν αποκλειστικά οι αποθηκευμένες προβλέψεις της τελικής αξιολόγησης.

### 11.4 Interpretation of Final Results

Το τελικό μοντέλο παρουσίασε Recall 94.74% και Precision 58.70%, με 3 False Negatives και 38 False Positives.

Το συνολικό κόστος, σύμφωνα με την προκαθορισμένη παραδοχή κόστους, είναι:

`Total Cost = 10 × 3 + 1 × 38 = 68`

Η συνολική εμπειρική conformal coverage είναι 86.60%, ενώ η κάλυψη ανά κλάση είναι 86.51% και 89.47%.

Οι παρατηρούμενες τιμές κάλυψης βρίσκονται κάτω από τον ονομαστικό στόχο του 90%.

Το REVIEW_REQUIRED Rate είναι 12.09%, αντιστοιχώντας σε περίπου 121 περιπτώσεις προς έλεγχο ανά 1000 παρατηρήσεις.

Ο πρόσθετος αυτός φόρτος πρέπει να ληφθεί υπόψη κατά τη μελλοντική ανάπτυξη του Agent 3.

### 11.5 Scientific Validity and Historical Test Exposure

Παρότι το test set είναι διαχωρισμένο από το development set σε επίπεδο System, είχε χρησιμοποιηθεί σε προηγούμενες revisions.

Συνεπώς, δεν μπορεί να χαρακτηριστεί ως pristine independent validation dataset.

Τα Cluster Bootstrap Confidence Intervals αποτυπώνουν τη δειγματοληπτική μεταβλητότητα υπό το συγκεκριμένο παγωμένο μοντέλο.

Δεν λαμβάνουν υπόψη την προηγούμενη έκθεση του test set ή τη μεταβλητότητα που προκύπτει από την εκπαίδευση διαφορετικών μοντέλων.

Για πλήρως ανεξάρτητη επικύρωση απαιτούνται νέα, προηγουμένως μη χρησιμοποιημένα Systems.

### 11.6 Frozen Model Integrity

Η ακεραιότητα του αποθηκευμένου μοντέλου επιβεβαιώθηκε μέσω ελέγχου SHA-256 πριν και μετά την τελική αξιολόγηση.

- Frozen Model Integrity: VERIFIED.
- Model Parameters Modified: NO.
- Threshold Modified: NO.
- Conformal Quantiles Modified: NO.
- Model Inference Repeated During Bootstrap: NO.

Τα τελικά αποτελέσματα αναφέρονται όπως προέκυψαν, χωρίς μεταγενέστερη βελτιστοποίηση του μοντέλου.

### Σημεία στον Κώδικα

- §3.2 — Group-Disjoint Development and Test Split.
- §9.3–9.4 — Final Model Definition and Fitting.
- §10.1 — Development Threshold Selection.
- §10.2 — Development Cluster Bootstrap.
- §12.1 — Final Model Packaging.
- §17.1 — Frozen Model and Test Set Verification.
- §17.2 — Final Held-Out Test Evaluation.
- §17.3 — Test Set Cluster Bootstrap.
- §17.4 — Final Test Results and Scientific Limitations.

---


## 12. Random Failure Stress Test (RNF)

### Αρχικό Πρόβλημα

Οι Random Failures δεν παρουσιάζουν σαφή προβλέψιμα μοτίβα στα διαθέσιμα χαρακτηριστικά των αισθητήρων.

Για τον λόγο αυτό εξαιρούνται από το supervised binary classification target και αξιολογούνται ξεχωριστά μέσω Stress Test.

### Διορθώσεις που Υλοποιήθηκαν

- Επιλέχθηκαν αποκλειστικά παρατηρήσεις Random Failures από development Systems.
- Προστέθηκαν assertions που επιβεβαιώνουν τη μη επικάλυψη με τα test Systems.
- Οι προβλέψεις πραγματοποιήθηκαν μέσω του τελικού αποθηκευμένου μοντέλου, χρησιμοποιώντας την κλάση `Agent1FailureDetector`.
- Χρησιμοποιήθηκε το σταθερό Cost-Sensitive Threshold 0.08.
- Καταγράφηκαν η πιθανότητα αστοχίας, η δυαδική απόφαση και η ένδειξη αβεβαιότητας.
- Ως περιπτώσεις αβεβαιότητας καταγράφονται οι καταστάσεις `UNCERTAIN` και `REVIEW_REQUIRED`.

### Αποτελέσματα Random Failure Stress Test

| Metric | Result |
| --- | ---: |
| Random Failure Samples | 12 |
| Detected Random Failures | 1 |
| Undetected Random Failures | 11 |
| Detection Rate | 8.33% |
| Uncertain Predictions | 1 |
| Uncertainty Rate | 8.33% |

Random Failure Group Separation: VERIFIED.

### Ερμηνεία Αποτελεσμάτων

Το τελικό μοντέλο ανίχνευσε μόνο μία από τις δώδεκα παρατηρήσεις Random Failures.

Το αποτέλεσμα αναδεικνύει την περιορισμένη δυνατότητα του Agent 1 να ανιχνεύει τυχαίες αστοχίες, οι οποίες ενδέχεται να μην είναι προβλέψιμες από τα διαθέσιμα χαρακτηριστικά των αισθητήρων.

Η χαμηλή ανιχνευσιμότητα δεν αποκρύπτεται και δεν παρουσιάζεται ως επιτυχής αντιμετώπιση των Random Failures.

Επιπλέον, το μικρό μέγεθος του δείγματος περιορίζει τη δυνατότητα γενίκευσης των αποτελεσμάτων.

Το συγκεκριμένο Stress Test πραγματοποιείται αποκλειστικά σε development Systems και δεν αποτελεί ανεξάρτητη αξιολόγηση της ικανότητας ανίχνευσης Random Failures.

### Τελικό Αποτέλεσμα

Οι Random Failures παραμένουν εκτός του supervised classification target και εξετάζονται ξεχωριστά ως επιστημονικός περιορισμός του Agent 1.

Τα αποτελέσματα του Stress Test δεν χρησιμοποιούνται για μεταγενέστερη προσαρμογή του τελικού μοντέλου.

### Σημεία στον Κώδικα

- §3.1 — Target Definition and Failure Label Preparation.
- §3.2 — Group-Disjoint Development and Test Split.
- §12.3 — Standalone Inference Interface.
- §13.2 — Random Failure Stress Test (Development Only).
- §18.1 — Scientific Limitations.

---


## 13. Power_W — Διευκρίνιση Χρήσης Χαρακτηριστικού

### Αρχικό Πρόβλημα

Το Power_W δεν περιλαμβανόταν πλέον στα χαρακτηριστικά εκπαίδευσης του Agent 1, χωρίς να έχει τεκμηριωθεί αυτή η αλλαγή.

### Διευκρίνιση της Υλοποίησης

**1. Χαρακτηριστικά Εκπαίδευσης**
- Ο Agent 1 χρησιμοποιεί τα Type, Air_temperature_K, Process_temperature_K, Rotational_speed_rpm, Torque_Nm και Tool_wear_min.
- Το FeatureEngineer υπολογίζει επιπλέον το Temp_diff_K.
- Το Power_W δεν περιλαμβάνεται στο training pipeline.
- **Σημεία στον κώδικα:** Τμήματα 0, 1.1, 2.2, 3.1 και 12.1.

**2. Χρήση του Power_W στην Ανάλυση**
- Το Power_W υπολογίζεται από τη ροπή και την περιστροφική ταχύτητα, σύμφωνα με τη σχέση P = T·ω.
- Χρησιμοποιείται στην Exploratory Data Analysis και στις οπτικοποιήσεις, όχι ως είσοδος του εκπαιδευμένου μοντέλου.
- **Σημεία στον κώδικα:** Τμήματα 11.1 και 11.2.

### Τελικό Αποτέλεσμα

Η τεκμηρίωση διαχωρίζει πλέον τα χαρακτηριστικά εκπαίδευσης από τις παράγωγες μεταβλητές που χρησιμοποιούνται για ανάλυση και οπτικοποίηση.

Δεν έχει πραγματοποιηθεί τεκμηριωμένη συγκριτική αξιολόγηση της απόδοσης με και χωρίς Power_W. Συνεπώς, δεν αποδίδεται η απουσία του σε αποδεδειγμένη βελτίωση της απόδοσης.

---


## 14. Revision #4 — Mondrian Conformal Prediction

### Παρατήρηση Καθηγητή

Η χρήση Isotonic Calibration δημιουργούσε εκφυλισμένο conformal quantile για την κλάση Healthy (`qhat_0 = 0`).

Απαιτήθηκε συγκριτική αξιολόγηση εναλλακτικών μεθόδων Mondrian Conformal Prediction.

### Διορθώσεις που Υλοποιήθηκαν

- Συγκρίθηκαν οι μέθοδοι Raw, Randomized και Sigmoid Mondrian Conformal.
- Η σύγκριση πραγματοποιήθηκε αποκλειστικά στο development set, μέσω πέντε group-disjoint επαναλήψεων.
- Επιλέχθηκε το Raw Mondrian Conformal, χωρίς εξωτερική βαθμονόμηση πιθανοτήτων.
- Χρησιμοποιήθηκε ξεχωριστό Conformal Calibration Set αποτελούμενο από 24 Systems.
- Υπολογίστηκαν διαφορετικά conformal quantiles ανά κλάση, με `alpha = 0.10`.

### Τελικό Αποτέλεσμα

Τα τελικά conformal quantiles είναι:

- `qhat_0 = 0.0008562469156458974`
- `qhat_1 = 0.8118537664413452`

Το προηγούμενο πρόβλημα του μηδενικού conformal quantile αντιμετωπίστηκε.

Η αναλυτική σύγκριση των τριών μεθόδων, τα αποτελέσματα κάλυψης και η τελική λογική των Prediction Sets παρουσιάζονται στην παρατήρηση 5 του παρόντος αρχείου.

### Σημεία στον Κώδικα του Notebook

- §7.2 — Probability Calibration Comparison.
- §9.2A–9.2B — Conformal Score Diagnostics and Ties.
- §9.3A–9.3C — Repeated Group-Disjoint Conformal Evaluation.
- §9.3D–9.3E — Minority Class Stability and Method Selection.
- §9.3F — Conformal Results Interpretation.
- §9.4 — Final Model Fitting and Conformal Quantiles.
- §12.1 — Final Model Packaging.
- §12.3 — Deployment Prediction and Uncertainty Logic.

---




## 15. Revision #4 — Αποφυγή Test Set Leakage

### Παρατήρηση Καθηγητή

Το test set έπρεπε να απομονωθεί πριν από τις διαδικασίες σύγκρισης μοντέλων, Hyperparameter Tuning, Probability Calibration και επιλογής Threshold.

### Διορθώσεις που Υλοποιήθηκαν

**1. Αρχικός διαχωρισμός δεδομένων**

Χρησιμοποιήθηκε GroupShuffleSplit με ομαδοποίηση βάσει της μεταβλητής System.

| Dataset | Systems | Observations |
| --- | ---: | ---: |
| Development Set | 96 | 7996 |
| Test Set | 24 | 1985 |

Προστέθηκαν assertions που επιβεβαιώνουν ότι δεν υπάρχει επικάλυψη Systems μεταξύ των δύο συνόλων.

**2. Development-Only Model Selection**

Οι διαδικασίες Class Imbalance Comparison, Baseline Comparison, Nested Cross-Validation, Hyperparameter Tuning, Probability Calibration και επιλογής Conformal Method πραγματοποιούνται αποκλειστικά στο development set.

**3. Τελικός διαχωρισμός δεδομένων**

| Dataset | Systems | Observations |
| --- | ---: | ---: |
| Final Training Set | 48 | 3941 |
| Threshold Selection Set | 24 | 2038 |
| Conformal Calibration Set | 24 | 2017 |
| Final Test Set | 24 | 1985 |

Τα τέσσερα σύνολα είναι διαχωρισμένα σε επίπεδο System.

**4. Χρήση του Test Set**

Μετά την οριστικοποίηση του μοντέλου, το test set χρησιμοποιήθηκε για:

- Δημιουργία Reference Cases για το Deployment Regression Test.
- Ελέγχους συνέπειας μεταξύ Notebook και Deployment Package.
- Τελική αξιολόγηση του παγωμένου μοντέλου.
- Υπολογισμό Cluster Bootstrap Confidence Intervals.

Δεν χρησιμοποιήθηκε για μεταγενέστερη επιλογή ή προσαρμογή των παραμέτρων του τελικού μοντέλου.

### Επιστημονικές Διευκρινίσεις

Η αρχική περιγραφική Exploratory Data Analysis πραγματοποιείται πριν από τον διαχωρισμό των δεδομένων.

Επιπλέον, το test set είχε εκτεθεί σε προηγούμενες revisions και συνεπώς δεν αποτελεί pristine independent validation dataset.

Η προηγούμενη έκθεση καταγράφεται ρητά ως επιστημονικός περιορισμός.

### Τελικό Αποτέλεσμα

Η τρέχουσα διαδικασία επιλογής και εκπαίδευσης του μοντέλου πραγματοποιείται αποκλειστικά στο development set.

Τα τελικά αποτελέσματα αξιολόγησης παρουσιάζονται στην παρατήρηση 11 του παρόντος αρχείου.

### Σημεία στον Κώδικα του Notebook

- §1.3 — Exploratory Data Analysis.
- §3.1 — Target Definition and Failure Label Preparation.
- §3.2 — Group-Disjoint Development and Test Split.
- §4.1–4.7 — Class Imbalance Handling and Group-Safe Evaluation.
- §5.1 — Baseline Model Comparison.
- §6.1–6.3 — Nested Cross-Validation and Hyperparameter Tuning.
- §7.1–7.2 — Probability Calibration.
- §8.1–8.5 — Development Cost Analysis and Exploratory Bootstrap.
- §9.3–9.4 — Final Development Subsets and Model Fitting.
- §10.1–10.2 — Threshold Selection and Development Cluster Bootstrap.
- §11.1–11.2 — Exploratory and Development Figures.
- §12.1–12.2 — Final Model Packaging and Group Separation Verification.
- §15.1–15.8 — Deployment Consistency and Regression Testing.
- §17.1–17.4 — Final Frozen Model Test Evaluation.
- §18.1 — Scientific Limitations.

---


## 16. Revision #4 — Επιλογή Plain XGBoost

### Παρατήρηση Καθηγητή

Παρότι το Plain XGBoost παρουσίαζε καλύτερα αποτελέσματα σε ορισμένες μετρικές της σύγκρισης Class Imbalance, το τελικό μοντέλο χρησιμοποιούσε Weighted XGBoost χωρίς επαρκή αιτιολόγηση.

### Διορθώσεις που Υλοποιήθηκαν

- Επαναλήφθηκε η σύγκριση των στρατηγικών Class Imbalance αποκλειστικά στο development set.
- Πραγματοποιήθηκε σύγκριση Plain και Weighted XGBoost σε πέντε διαφορετικούς group-disjoint διαχωρισμούς.
- Η αξιολόγηση βασίστηκε στο Recall και στο κόστος λανθασμένων αποφάσεων, με λόγο κόστους 10:1.
- Στη συγκριτική αξιολόγηση χρησιμοποιήθηκε Sigmoid Calibration και για τα δύο μοντέλα.
- Η τελική επιλογή χρήσης Raw probabilities προέκυψε από τη ξεχωριστή σύγκριση Probability Calibration.

### Τελικό Αποτέλεσμα

Το Plain XGBoost παρουσίασε περίπου 7.8% χαμηλότερο μέσο κόστος, διατηρώντας παρόμοιο Recall.

Επιλέχθηκε επομένως το Plain XGBoost (`scale_pos_weight = 1.0`), χωρίς SMOTE.

Το διαφορετικό κόστος των λανθασμένων αποφάσεων αντιμετωπίζεται μέσω του Cost-Sensitive Threshold 0.08.

Η επιλογή βασίζεται στα εμπειρικά αποτελέσματα της σύγκρισης και όχι σε αποδεδειγμένη στατιστική υπεροχή.

Οι αναλυτικοί συγκριτικοί πίνακες και η τελική διαμόρφωση του μοντέλου παρουσιάζονται στην παρατήρηση 9 του παρόντος αρχείου.

### Σημεία στον Κώδικα του Notebook

- §4.4 — Class Imbalance Strategy Comparison.
- §4.5–4.7 — Development-Only Cost Comparison.
- §7.1–7.2 — Probability Calibration Comparison.
- §9.3–9.4 — Final Raw Mondrian Model.
- §10.1 — Final Cost Threshold Selection.
- §12.1 — Final Model Packaging.

---

## 17. Revision #4 — Automated Deployment Regression Testing

### Αρχικό Πρόβλημα

Το αρχικό `test_agent1.py` λειτουργούσε ως Smoke Test, χωρίς να επιβεβαιώνει ότι οι προβλέψεις του αποθηκευμένου μοντέλου παρέμεναν ίδιες με εκείνες του notebook.

### Διορθώσεις που Υλοποιήθηκαν

**1. Δημιουργία Reference Cases**

- Δημιουργήθηκε το αρχείο `reference_cases.json` με 100 περιπτώσεις από το test set.
- Περιλαμβάνονται υγιείς παρατηρήσεις, αστοχίες, ελλιπείς θερμοκρασιακές μετρήσεις και περιπτώσεις κοντά στο Threshold.
- Αποθηκεύονται οι αναμενόμενες έξοδοι του τελικού μοντέλου.

**2. Αυτοματοποιημένο Regression Test**

Το `test_agent1.py` συγκρίνει τις εξόδους του `predict_failure()` με τις αποθηκευμένες τιμές:

- Failure Probability, με απόλυτη ανοχή `1e-6`.
- Prediction.
- Prediction Set.
- Uncertainty Status.
- Cost-Sensitive Threshold.
- Agent 2 Routing.
- Conformal Alpha.

Σε περίπτωση ασυμφωνίας εμφανίζεται η περίπτωση που απέτυχε και η εκτέλεση τερματίζεται με `sys.exit(1)`.

**3. Εσκεμμένη Αποτυχία του Regression Test**

- Το Threshold του αποθηκευμένου μοντέλου τροποποιήθηκε προσωρινά από 0.08 σε 0.99.
- Το Regression Test εντόπισε ασυμφωνία στην πρώτη περίπτωση και επέστρεψε Exit Code 1.
- Το αρχικό μοντέλο επαναφέρθηκε και το Regression Test εκτελέστηκε ξανά επιτυχώς.

### Αποτελέσματα

| Test | Result |
| --- | --- |
| Reference Cases | 100/100 PASS |
| Intentional Threshold Error | DETECTED |
| Restored Model Verification | 100/100 PASS |
| Machine Type Compatibility | PASS |
| Input Validation | PASS |

### Τελικό Αποτέλεσμα

Το Deployment Package διαθέτει πλέον αυτοματοποιημένο Regression Test, το οποίο εκτελείται ανεξάρτητα από το notebook.

Οι έλεγχοι επιβεβαιώνουν τη συνέπεια των προβλέψεων και όχι την ανεξάρτητη προβλεπτική απόδοση του μοντέλου.

### Σημεία στον Κώδικα

- §12.1 — Reference Case Generation.
- §14.1 — Standalone Automated Regression Test.
- §14.2–14.3 — Dependencies and Regression Test Execution.
- §15.8 — Intentional Regression Failure Test.
- §16.1 — Final Deployment Package Export.

---

---

## 18. Revision #4 — Updated Bootstrap Confidence Intervals

### Αρχικό Πρόβλημα

Οι αλλαγές στη μεθοδολογία διαχωρισμού των δεδομένων, στην επιλογή του μοντέλου και στο Cost-Sensitive Threshold απαιτούσαν επικαιροποίηση των αποτελεσμάτων της Ενότητας 11.

### Διορθώσεις που Υλοποιήθηκαν

- Το Cluster Bootstrap πραγματοποιείται πλέον στο development threshold-selection subset.
- Πραγματοποιήθηκαν 2.000 επαναδειγματοληψίες ανά System, σε 24 Systems.
- Το τελικό Cost-Sensitive Threshold παρέμεινε σταθερό στο 0.08.
- Και οι 2.000 επαναδειγματοληψίες ήταν έγκυρες.
- Υπολογίστηκαν Bootstrap Percentile Confidence Intervals 95%.

### Επικαιροποιημένα Αποτελέσματα

| Metric | Estimate | 95% CI |
| --- | ---: | --- |
| Precision | 0.5966 | [0.4444, 0.7255] |
| Recall | 0.9726 | [0.9206, 1.0000] |
| F1-Score | 0.7396 | [0.6052, 0.8345] |
| ROC-AUC | 0.9959 | [0.9925, 0.9982] |
| Average Precision | 0.9315 | [0.8563, 0.9713] |

### Τελικό Αποτέλεσμα

Τα αποτελέσματα αυτά αντιστοιχούν στα development αποτελέσματα της παρατήρησης 11.

Τα διαστήματα εμπιστοσύνης έχουν περιγραφικό χαρακτήρα, καθώς η επιλογή του Threshold και η εκτίμηση των μετρικών πραγματοποιούνται στο ίδιο development subset.

Συνεπώς, δεν αποτελούν ανεξάρτητη εκτίμηση της προβλεπτικής απόδοσης του τελικού μοντέλου.

### Σημεία στον Κώδικα

- §10.1 — Final Cost Threshold Selection (Development Only).
- §10.2 — Development Cluster Bootstrap (95% CI).


---

## 19. Revision #4 — Updated RNF Stress Test

### Αρχικό Πρόβλημα

Η αλλαγή του τελικού μοντέλου και η απομόνωση του test set απαιτούσαν επανάληψη του Random Failure Stress Test και επικαιροποίηση των αποτελεσμάτων της Ενότητας 12.

### Διορθώσεις που Υλοποιήθηκαν

- Επιλέχθηκαν αποκλειστικά παρατηρήσεις Random Failures από development Systems.
- Προστέθηκαν assertions που επιβεβαιώνουν τη μη επικάλυψη με τα test Systems.
- Οι προβλέψεις πραγματοποιήθηκαν μέσω του τελικού αποθηκευμένου Agent 1.
- Καταγράφηκαν η πιθανότητα αστοχίας, η δυαδική απόφαση και η κατάσταση αβεβαιότητας.
- Ως περιπτώσεις αβεβαιότητας καταγράφονται οι καταστάσεις `UNCERTAIN` και `REVIEW_REQUIRED`.

### Επικαιροποιημένα Αποτελέσματα

| Metric | Previous Results | Updated Results |
| --- | ---: | ---: |
| Random Failure Samples | 19 | 12 |
| Detected Random Failures | 1 | 1 |
| Detection Rate | 5.26% | 8.33% |
| Uncertain Predictions | 2 | 1 |
| Uncertainty Rate | 10.53% | 8.33% |

### Τελικό Αποτέλεσμα

Η δυνατότητα ανίχνευσης Random Failures παραμένει περιορισμένη.

Η αύξηση του Detection Rate δεν αποτελεί τεκμήριο βελτίωσης της απόδοσης, καθώς τα αποτελέσματα προέρχονται από διαφορετικά σύνολα παρατηρήσεων.

Το μικρό μέγεθος του δείγματος περιορίζει τη δυνατότητα γενίκευσης των αποτελεσμάτων.

Τα επικαιροποιημένα αποτελέσματα παρουσιάζονται επίσης στην παρατήρηση 12.

### Σημεία στον Κώδικα

- §3.1 — Target Definition and Failure Label Preparation.
- §3.2 — Group-Disjoint Development and Test Split.
- §13.2 — Random Failure Stress Test (Development Only).

---


## 20. Revision #5 — Response Documentation Cleanup

### Παρατήρηση Καθηγητή

Το response_to_supervisor.md περιείχε αποτελέσματα προηγούμενων revisions που δεν αντιστοιχούσαν πλέον στην τρέχουσα υλοποίηση του Agent 1.

### Διορθώσεις που Υλοποιήθηκαν

- Επικαιροποιήθηκαν τα αποτελέσματα της σύγκρισης Class Imbalance.
- Επικαιροποιήθηκε η επιλογή Probability Calibration.
- Διορθώθηκαν οι αναφορές στο τελικό Cost-Sensitive Threshold.
- Επικαιροποιήθηκαν τα αποτελέσματα Mondrian Conformal Prediction, Cluster Bootstrap και Random Failure Stress Test.
- Διατηρήθηκε η αρίθμηση των προηγούμενων παρατηρήσεων του καθηγητή.
- Επανεξετάστηκαν οι παραπομπές στις αντίστοιχες ενότητες του Notebook.

### Τρέχουσα Διαμόρφωση

| Parameter | Current Configuration |
| --- | --- |
| Classifier | Plain XGBoost |
| Probability Calibration | None (Raw) |
| Conformal Method | Raw Mondrian |
| Conformal Alpha | 0.10 |
| Cost-Sensitive Threshold | 0.08 |
| Cost Ratio (FN:FP) | 10:1 |

### Σημεία στον Κώδικα του Notebook

- §4.4–4.7 — Class Imbalance and Cost Comparison.
- §7.2 — Probability Calibration Comparison.
- §9.3–9.4 — Final Raw Mondrian Model.
- §10.1 — Final Cost Threshold Selection.
- §10.2 — Development Cluster Bootstrap.
- §12.1 — Final Model Packaging.
- §13.2 — Random Failure Stress Test.
- §17.1–17.4 — Final Frozen Model Test Evaluation.

### Τελικό Αποτέλεσμα

Η τεκμηρίωση επικαιροποιήθηκε ώστε να αντιστοιχεί στην τρέχουσα υλοποίηση του Agent 1, χωρίς αλλαγή των παραμέτρων του παγωμένου μοντέλου.

---


## 21. Revision #5 — Final Frozen Model Test Evaluation

### Παρατήρηση Καθηγητή

Απαιτήθηκε μία τελική αξιολόγηση του παγωμένου μοντέλου στις 24 μηχανές του test set, χωρίς μεταγενέστερη τροποποίηση των παραμέτρων του.

Ζητήθηκε η παρουσίαση των Precision, Recall, Cost, Conformal Coverage ανά κλάση και REVIEW_REQUIRED Rate, με Cluster Bootstrap Confidence Intervals ανά System.

### Διορθώσεις που Υλοποιήθηκαν

- Φορτώθηκε το ήδη αποθηκευμένο Deployment Package.
- Επιβεβαιώθηκε η απουσία επικάλυψης Systems μεταξύ development και test set.
- Αξιολογήθηκαν 1985 παρατηρήσεις από 24 Systems.
- Διατηρήθηκε σταθερό το Cost-Sensitive Threshold στο 0.08.
- Διατηρήθηκαν σταθερά τα conformal quantiles και το alpha = 0.10.
- Πραγματοποιήθηκαν 2000 Cluster Bootstrap επαναλήψεις με επαναδειγματοληψία ολόκληρων Systems.
- Τα Bootstrap Confidence Intervals υπολογίστηκαν από τις ήδη αποθηκευμένες προβλέψεις, χωρίς επανάληψη του model inference.
- Επιβεβαιώθηκε η ακεραιότητα του αποθηκευμένου μοντέλου μέσω SHA-256 πριν και μετά την αξιολόγηση.

### Confusion Matrix

| Actual / Predicted | No Failure | Failure |
| --- | ---: | ---: |
| No Failure | 1890 | 38 |
| Failure | 3 | 54 |

### Final Test Results

| Metric | Estimate | 95% Cluster Bootstrap CI |
| --- | ---: | --- |
| Precision | 0.5870 | [0.4545, 0.7143] |
| Recall | 0.9474 | [0.8793, 1.0000] |
| Total Cost | 68.0000 | [34.0000, 109.0000] |
| Cost per 1000 | 34.2569 | [17.0980, 54.0297] |
| Overall Coverage | 0.8660 | [0.8252, 0.8995] |
| Class 0 Coverage | 0.8651 | [0.8221, 0.9002] |
| Class 1 Coverage | 0.8947 | [0.8000, 0.9605] |
| REVIEW_REQUIRED Rate | 0.1209 | [0.0881, 0.1604] |

Και οι 2000 Bootstrap επαναλήψεις ήταν έγκυρες.

### Ερμηνεία Αποτελεσμάτων

Το τελικό μοντέλο ανίχνευσε 54 από τις 57 πραγματικές παρατηρήσεις αστοχίας, επιτυγχάνοντας Recall 94.74%.

Καταγράφηκαν 3 False Negatives και 38 False Positives.

Η εμπειρική συνολική κάλυψη του Mondrian Conformal Prediction ήταν 86.60%, ενώ η κάλυψη ανά κλάση ήταν 86.51% και 89.47%.

Οι παρατηρούμενες τιμές κάλυψης είναι χαμηλότερες από τον ονομαστικό στόχο του 90%.

Το ποσοστό REVIEW_REQUIRED ήταν 12.09%.

### Επιστημονικές Διευκρινίσεις

- Το test set είχε εκτεθεί σε προηγούμενες revisions και δεν αποτελεί pristine independent validation dataset.
- Τα Confidence Intervals αποτυπώνουν τη δειγματοληπτική αβεβαιότητα υπό το συγκεκριμένο παγωμένο μοντέλο και όχι την αβεβαιότητα εκπαίδευσης ή την επίδραση της προηγούμενης έκθεσης του test set.
- Ο περιορισμένος αριθμός των 24 test Systems περιορίζει τη γενικευσιμότητα των αποτελεσμάτων.
- Δεν πραγματοποιήθηκε μεταγενέστερο retraining, tuning, calibration, threshold optimization ή conformal quantile adjustment.

### Σημεία στον Κώδικα του Notebook

- §3.2 — Development and Test Set Separation.
- §12.1 — Final Model Packaging.
- §12.3 — Standalone Prediction Interface.
- §17.1 — Frozen Model and Test Set Verification.
- §17.2 — Final Held-Out Test Evaluation (Frozen Package).
- §17.3 — Test Set Cluster Bootstrap (95% CI).
- §17.4 — Final Test Results and Scientific Limitations.

### Τελικό Αποτέλεσμα

Η τελική αξιολόγηση ολοκληρώθηκε χωρίς τροποποίηση του παγωμένου μοντέλου.

Τα αποτελέσματα παρουσιάζονται όπως προέκυψαν, χωρίς μεταγενέστερη βελτιστοποίηση.

---


## 22. Revision #5 — Interpretation of Empty Prediction Sets and REVIEW_REQUIRED Policy

### Παρατήρηση Καθηγητή

Απαιτήθηκε η ερμηνεία των κενών Prediction Sets που προκύπτουν από το Mondrian Conformal Prediction και η αποσαφήνιση του πρόσθετου φόρτου ελέγχων που θα πρέπει να διαχειριστεί ο Agent 3.

### Διορθώσεις που Υλοποιήθηκαν

Προστέθηκε ξεχωριστή ενότητα ερμηνείας της αβεβαιότητας στο Notebook (§9.3G).

Τα τελικά conformal quantiles είναι:

- `qhat_0 = 0.0008562469156458974`
- `qhat_1 = 0.8118537664413452`

Ισχύει:

`qhat_0 + qhat_1 ≈ 0.81271 < 1`

Επομένως, οι περιοχές αποδοχής των δύο κλάσεων δεν επικαλύπτονται και δεν μπορούν να προκύψουν ambiguous prediction sets με την τελική διαμόρφωση του μοντέλου.

Το κενό Prediction Set αποτελεί τη ζώνη αβεβαιότητας, στην οποία καμία από τις δύο κλάσεις δεν ικανοποιεί το αντίστοιχο conformal inclusion criterion.

Στις περιπτώσεις αυτές επιστρέφεται η κατάσταση `REVIEW_REQUIRED`.

### Αποτελέσματα

| Metric | Value |
| --- | ---: |
| Mean Development Empty Set Rate | 8.22% |
| Final Test Singleton Rate | 87.91% |
| Final Test Empty Set Rate | 12.09% |
| Final Test Ambiguous Set Rate | 0.00% |
| Final Test REVIEW_REQUIRED Rate | 12.09% |
| 95% Cluster Bootstrap CI for REVIEW_REQUIRED | [8.81%, 16.04%] |

### Σύνδεση με τον Agent 3

Με βάση τα αποτελέσματα του τελικού test set, περίπου 121 ανά 1000 παρατηρήσεις απαιτούν πρόσθετο έλεγχο.

Ο μελλοντικός Agent 3 θα πρέπει να λαμβάνει υπόψη:

- Τον πρόσθετο φόρτο ελέγχων.
- Το κόστος διαχείρισης της αβεβαιότητας.
- Την ανάγκη περαιτέρω αξιολόγησης των περιπτώσεων REVIEW_REQUIRED.

Η κατάσταση REVIEW_REQUIRED αποτελεί ξεχωριστή πληροφορία από την Cost-Sensitive Binary Decision.

Δεν τροποποιεί το threshold 0.08 ούτε την υπάρχουσα πολιτική δρομολόγησης προς τον Agent 2.

Ο μηχανισμός διαχείρισης των πρόσθετων ελέγχων από τον Agent 3 δεν έχει ακόμη υλοποιηθεί.

### Σημεία στον Κώδικα του Notebook

- §9.3C — Repeated Development Conformal Evaluation.
- §9.3F — Conformal Results Interpretation.
- §9.3G — Interpretation of Empty Prediction Sets and Review Policy.
- §9.4 — Final Model and Conformal Quantiles.
- §12.3 — Prediction Set and Uncertainty Status Logic.
- §17.2 — Final Test Evaluation.
- §17.3 — Test Set Cluster Bootstrap.

### Τελικό Αποτέλεσμα

Η δημιουργία κενών Prediction Sets ερμηνεύεται ως συνέπεια της επιλεγμένης μεθοδολογίας Mondrian Conformal Prediction και όχι ως προγραμματιστικό σφάλμα.

Ο πρόσθετος φόρτος ελέγχων ποσοτικοποιήθηκε και καταγράφηκε ως παράμετρος που θα πρέπει να ληφθεί υπόψη κατά τη μελλοντική ανάπτυξη του Agent 3.

---


## 23. Revision #5 — Scientific Limitations

### Παρατήρηση Καθηγητή

Απαιτήθηκε η συγκεντρωτική καταγραφή των επιστημονικών περιορισμών της τελικής υλοποίησης του Agent 1.

### Διορθώσεις που Υλοποιήθηκαν

Προστέθηκε ξεχωριστή ενότητα Scientific Limitations στο Notebook (§18.1).

#### 1. Limited Training Data

Το τελικό μοντέλο εκπαιδεύεται σε 48 από τα 120 διαθέσιμα Systems (40%).

| Dataset | Systems |
| --- | ---: |
| Final Training Set | 48 |
| Threshold Selection Set | 24 |
| Conformal Calibration Set | 24 |
| Final Test Set | 24 |
| Total | 120 |

Ο συγκεκριμένος διαχωρισμός περιορίζει τα διαθέσιμα δεδομένα εκπαίδευσης, αλλά είναι απαραίτητος για την επιλεγμένη μεθοδολογία ανεξάρτητης επιλογής threshold και split-conformal calibration.

**Σημεία στον κώδικα του Notebook:** §3.2, §9.3–9.4 και §10.1.

#### 2. Random Failure Detection

Οι Random Failures εξαιρούνται από τον στόχο της επιβλεπόμενης δυαδικής ταξινόμησης και αξιολογούνται ξεχωριστά μέσω Stress Test.

Ανιχνεύθηκε μόνο 1 από τις 12 παρατηρήσεις Random Failure, με Detection Rate 8.33%.

Το αποτέλεσμα αναδεικνύει την περιορισμένη δυνατότητα του μοντέλου να ανιχνεύει τυχαίες αστοχίες που ενδέχεται να μην είναι προβλέψιμες από τα διαθέσιμα χαρακτηριστικά.

**Σημεία στον κώδικα του Notebook:** §3.1 και §13.2.

#### 3. Historical Test Set Exposure

Παρότι το τελικό test set είναι διαχωρισμένο από το development set σε επίπεδο System, είχε εκτεθεί σε προηγούμενες revisions.

Επομένως, δεν μπορεί να θεωρηθεί pristine independent validation dataset.

Η τελική αξιολόγηση πραγματοποιήθηκε χωρίς μεταγενέστερη τροποποίηση του παγωμένου μοντέλου.

Απαιτείται περαιτέρω αξιολόγηση σε προηγουμένως μη χρησιμοποιημένα Systems.

**Σημεία στον κώδικα του Notebook:** §3.2 και §17.1–17.4.

#### 4. Empirical Conformal Coverage

| Metric | Final Test Result |
| --- | ---: |
| Nominal Coverage Target | 90.00% |
| Overall Coverage | 86.60% |
| Class 0 Coverage | 86.51% |
| Class 1 Coverage | 89.47% |
| REVIEW_REQUIRED Rate | 12.09% |

Η εμπειρική κάλυψη στο τελικό test set είναι χαμηλότερη από τον ονομαστικό στόχο του 90%.

Επιπλέον, το ποσοστό REVIEW_REQUIRED αντιπροσωπεύει πρόσθετο λειτουργικό φόρτο, ο οποίος θα πρέπει να ληφθεί υπόψη κατά τη μελλοντική ανάπτυξη του Agent 3.

**Σημεία στον κώδικα του Notebook:** §9.3G, §17.2 και §17.3.

### Συγκεντρωτική Τεκμηρίωση

- §17.4 — Final Test Results and Scientific Limitations.
- §18.1 — Scientific Limitations.

### Τελικό Αποτέλεσμα

Οι επιστημονικοί περιορισμοί της τελικής υλοποίησης καταγράφονται ρητά, χωρίς απόκρυψη δυσμενών αποτελεσμάτων ή υπερεκτίμηση της γενικευσιμότητας του μοντέλου.

---









