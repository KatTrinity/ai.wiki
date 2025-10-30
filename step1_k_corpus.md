💯 Exactly right — that’s the perfect mental model.
Let’s stretch your **library analogy** just a tiny bit more so it locks in:

---

### 🏛️ The “Library” Analogy

| Real term               | Library version                             | Meaning                                                                                                |
| ----------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Corpus**              | 📚 The entire library                       | All the books/chunks you’ve embedded — the full searchable database.                                   |
| **Corpus size**         | 🧮 Number of books on the shelves           | The `.count()` call tells you how many total chunks/vectors exist.                                     |
| **Candidate pool (k)**  | 🎒 How many books you can check out at once | You can’t read every book each time, so you grab a small % to inspect more closely.                    |
| **pct, cap, floor**     | Library policies                            | “You can borrow 0.6 % of all books, but at least 60 and at most 200.”                                  |
| **messy / short query** | A vague request to the librarian            | If your question is fuzzy (“books about ghosts?”), the librarian widens the pool (lets you take more). |
| **prefiltered**         | You already narrowed to a genre/section     | If you already said “only history books,” the pool shrinks.                                            |
| **strategy = 'direct'** | Actually walking the aisles to count books  | Slower but always accurate; vs. **'cached'**, which uses yesterday’s shelf count.                      |

---

### 🧠 So `step1_k_corpus` does this:

1. **Walks the aisles** (or checks the cached tally) → finds out how big the library is.
2. **Applies your checkout policy** (the heuristics in `choose_k_dense`).
3. **Returns** how many books you’re allowed to borrow this round (`k_used`) and how many exist in total (`corpus_size`).

Then later steps — reranking, fusion, etc. — decide *which* books you actually read first.

---

So yeah — you nailed it.
Your line:

> “it’s like loading all the titles from a library, see how big the library is, then the number of books you can check out at any given time is a percent of the total number of books”

✅ That’s exactly what `step1_k_corpus` does.
