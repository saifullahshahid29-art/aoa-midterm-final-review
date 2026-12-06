# Final Course Content Source Map — Analysis of Algorithms Midterm Learning Studio

This document maps every major topic, algorithm, recurrence, proof, and example in `Analysis_of_Algorithms_Midterm_Learning_Studio_FINAL.html` to its verified source in `AoA_Midterm_Source_Pack_for_Gemini (1).zip`, and records where rough handwritten notes or slide shortcuts were mathematically corrected.

---

## 1. Supplied Source Inventory

| Source File | Scope Verified | Notes on Authority |
|---|---|---|
| `Lecture_01.pptx` | Algorithm definition, problem-solving workflow, paradigm overview | Primary course scope |
| `Lecture_02.pptx` | Six properties of a valid algorithm (`I-O-F-D-E-G`), valid vs. invalid examples | Primary course scope |
| `Lecture_03.pptx` | Time/space complexity, growth hierarchy, Best/Avg/Worst, counting operations in loops/nested loops/conditionals/halving loops | Primary course scope; Best/Avg/Worst vs. Ω/Θ/O clarified |
| `Lecture_04.pptx` | Formal Big O, Big Ω, Big Θ definitions & proofs; Little o & Little ω | Primary course scope; Little o/ω formal `∀ c > 0` / limit definition corrected |
| `Lecture_10.pptx` | Recursion & Back-Substitution method (Binary Search, Factorial, `T(n-1)+n`, `2T(n/2)+n`) | Primary course scope |
| `Lecture_11.pptx` | Master Theorem (dividing `aT(n/b)+nᵏ logᵖ n`, all cases/subcases), Decreasing recurrences (`aT(n-b)+O(nᵏ)`), Non-applicable examples (Slide 26) | Primary course scope; tight `Θ(a^(n/b))` vs. loose `O(nᵏ·a^(n/b))` clarified; Slide 26 XML verified (`2ⁿ` and `T(√n)+1`) |
| `Assignment_1_Question_Paper.pdf` | Q1 (Big O & Ω), Q2 (Big Ω with negative terms & radical), Q3 (Big Ω with negative/log terms, fixed `n₀=64`) | Primary assignment scope |
| `Assignment_2_Question_Paper.pdf` & `Assignment_2_Teacher_Solution.pdf` | 5 back-substitution recurrences (10-page teacher solution key) | Primary assignment scope; independently verified |
| `Handwritten_Notes_Combined.pdf` (53 pp.) | `myNotes.zip` (pp. 3–22), `Hasan_Notes1.pdf` (pp. 24–41), `Hasan_Notes2.zip` (pp. 43–53) | Secondary study notes; independently verified and corrected where rough |
| **Not Supplied** | Lectures 5–9 (full slide decks) and official midterm syllabus | Not fabricated; only topics verified in supplied files are taught as course content |

---

## 2. Sorting Lab Source Map

| Algorithm | Source Evidence | Implementation & Corrections in FINAL |
|---|---|---|
| **Bubble Sort** | Lecture 3; `myNotes` p. 16; `Hasan_Notes1` pp. 35–36 | Adjacent swap with early-exit `swapped` flag (`O(n)` best, `O(n²)` worst). Corrects rough note slip (`Hasan_Notes1` p. 24) that wrote `n²` for best case. |
| **Selection Sort** | Lectures 3, 10; `Hasan_Notes1` pp. 37–38 (`[7, 4, 10, 8, 3, 1]`) | Minimum selection (`minIdx`), always `Θ(n²)` comparisons and `≤ n − 1` swaps. |
| **Insertion Sort** | Lecture 3; `myNotes` p. 15; `Hasan_Notes1` pp. 38–39 (`[7, 4, 10, 8, 3, 1]`) | Shift-based insertion (`key`/`temp` lifted, larger elements shifted right), `Θ(n)` best, `Θ(n²)` worst. |
| **Merge Sort** | Lectures 10–11; `myNotes` p. 17; `Hasan_Notes1` p. 41; `Hasan_Notes2` pp. 43–44 | Clean divide-and-merge with temporary array and copy-back visualization (`T(n) = 2T(n/2) + n → Θ(n log n)`). Corrects transcription slips in `Hasan_Notes2` p. 43–44. |
| **Quick Sort** | Lecture 10 (balanced recurrence); `myNotes` p. 19; `Hasan_Notes2` pp. 44–45 ("Lecture #9") | Reconstructed into one consistent, verified **First-Element Two-Pointer Partition**: `pivot = arr[low]`, `start` right while `arr[start] <= pivot`, `end` left while `arr[end] > pivot`, swap while `start < end`, `swap(arr[low], arr[end])`, return `loc = end`, recurse `[low..loc-1]` and `[loc+1..high]`. Missing pointer boundary guards (`start <= high`, `end >= low`) cleanly reconstructed. |
| **Heap Sort** | Standard Sorting Lab reference (preserved from Phase 2) | Guaranteed `Θ(n log n)` in-place with synchronized binary tree and array; clearly marked as standard reference in Module 9. |

---

## 3. Midterm Studio Module-by-Module Source Map

| Studio Module | Topics & Worked Examples | Verified Source Citations | Corrections / Clarifications Applied |
|---|---|---|---|
| **1. Foundations** | Algorithm vs. program, 6 properties (`I-O-F-D-E-G`), valid/invalid examples & quiz | Lectures 1–2 (L2 Slides 8–17) | Notes that unprovided lectures (5–9) are not assumed. |
| **2. Trace Code** | Interactive step-by-step dry run of single loop, nested loop, `if/else`, halving `while`, recursive factorial | Lecture 3 (Slides 31, 34, 38, 47); Lecture 10 (Slide 9); `Hasan_Notes1` pp. 24–27, 40 | Deterministic step-by-step trace matching exact C++ semantics. |
| **3. Time & Space** | Operation counting vs. stopwatch, growth hierarchy `O(1)..O(n!)`, doubling explorer | Lecture 3 (Slides 10, 14, 18–29); `Hasan_Notes1` p. 24 | **Clarification C1:** Best/Avg/Worst are input cases while Ω/Θ/O are asymptotic bounds (not 1-to-1 equivalents). |
| **4. Code → Big-O** | 8 patterns: basic statements, single loop, sequential blocks, triple nested, triangular `N(N+1)/2`, `if/else`, halving `log n`, combined `n log n + n` | Lecture 3 (Slides 30–48); `Hasan_Notes1` pp. 24–27 | Explicitly distinguishes sequential addition vs. nested multiplication. |
| **5. O / Ω / Θ Proofs** | 10 proof problems: `5n²+2n+1` (L4 S10), `10n²+6n+4` (A1 Q1.1), `6n⁴+3n³+2` (A1 Q1.2), `5n³+2n²+10` at `n₀=5` (A1 Q1.3), `4n³−5n²+2` (A1 Q2.1), `√(9n²−5n)` (A1 Q2.3), `3n−2log₂n` (A1 Q3.1), `2n²−n log₂n` (A1 Q3.2), `n²−4n log₂n` at `n₀=64` (A1 Q3.4), `2n⁴+3n³−2n²+2` (L4 / Notes pp. 20, 32–33) | Lecture 4 (Slides 10–22); Assignment 1 (Q1–Q3); `myNotes` pp. 20–22; `Hasan_Notes1` pp. 28–33 | Numeric table explicitly labeled **Finite Sample Check (Not a Proof)**; algebraic proof steps required for all `n ≥ n₀`. **Clarification C2:** Little o/ω formal `∀ c > 0` / limit definition. |
| **6. Back Substitution** | `T(n/2)+1`, `T(n-1)+1`, `T(n-1)+n`, `2T(n/2)+n` | Lecture 10 (Slides 5–18); `myNotes` pp. 6, 11–14; `Hasan_Notes2` pp. 46–48 | **Clarification C5:** Notes `2T(n/2)+n` is balanced Quick Sort model vs. `Θ(n²)` worst case. |
| **7. Master Theorem** | Quick Reference table (Cases 1, 2a/2b/2c, 3a/3b); 8 worked dividing examples (L11 Slides 8–15); 4 exam-style practice Qs; 5 decreasing examples (L11 Slides 20–24); 5 non-applicable examples (L11 Slide 26) | Lecture 11 (Slides 6–26); `myNotes` pp. 5, 7, 9; `Hasan_Notes2` pp. 51–53 | **Fixed Slide 26:** `T(n) = T(√n) + 1` (not `2T(√n)+1`). **Verified XML:** `2ⁿ` exponential (`C3`). **Corrected `Hasan_Notes2` p. 52:** `√2 T(n/2)+log n` is `a = √2 → Θ(√n)`, not `O(n)`. **Clarification C4:** Decreasing `a > 1` tight bound is `Θ(a^(n/b))` while Lecture 11's `O(nᵏ·a^(n/b))` is a valid looser upper bound. |
| **8. Assignment 2 (5 Qs)** | Q1 `T(n-1)+log n → Θ(n log n)`, Q2 `2T(n/2)+n log n → Θ(n log² n)`, Q3 `2T(n/2)+n/log n → Θ(n log log n)`, Q4 `2T(√n)+1 → Θ(log n)`, Q5 `2T(√n)+log n → Θ(log n·log log n)` | Assignment 2 Question Paper; Assignment 2 Teacher Solution (pp. 1–10); `myNotes` pp. 3–4, 8, 10; `Hasan_Notes2` pp. 47, 49–50 | Independently verified all 5 solutions; noted exact base stop `k = n − 1` in Q1 (`log 1 = 0` preserves sum) and tight `Θ` bounds alongside teacher `O` notation. |
| **9. Search & Exam Studio** | Iterative & Recursive Binary Search + Linear Search; Course Evidence table; 4 integrated exam-style problems; 5-level practice bank | Lectures 1, 3, 10, 11; `myNotes` pp. 16–18; `Hasan_Notes1` pp. 34–35; All supplied assignments | Corrected `myNotes` p. 18 Binary Search `l = a[0]` value-vs-index slip to proper indices `left = 0`, `right = n − 1`. |
