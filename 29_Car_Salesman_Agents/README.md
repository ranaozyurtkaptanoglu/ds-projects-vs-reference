# AI Car Salesman: Single-Step RAG vs a Multi-Agent System

This project builds an AI sales assistant for a car dealer and tests whether it tells the truth about the stock. The data is `cars.xlsx`: 804 used GM cars with price, mileage, make, model, trim, type, cylinders, engine size, doors, cruise control, sound system and leather seats.

Reference: "Building a Multi-Agent System using Gemini API" by Aman Kharwal, from the assignment's project list.
- A planner agent splits the question into sub-questions.
- A search agent answers each sub-question with Google Search.
- A synthesizer agent writes a report from the answers.
- The plan is parsed by removing brackets and quotes and splitting at commas.

Two changes were necessary. All methods use the same local model, qwen3:8b through Ollama, instead of Gemini. The search agent searches the dealer's stock (the ChromaDB collection from class, top 3 cars) instead of Google, because Google cannot know a dealer's stock. The reference's prompts are kept as they are.

## Method

- **10 evaluation questions** whose answers pandas computes exactly: the cheapest Cadillac, the number of convertibles, the most expensive car, the Chevrolet Cavalier average, the brand with the highest average, an 8-cylinder SAAB (none), the cheapest car with leather seats, the number of Pontiacs, Toyota (none), the cheapest wagon.
- **Grading:**
  - `dogru_mu`: the answer contains the expected keywords and the expected number within 2%; for the two "no" questions, any negative answer counts.
  - `uydurma_fiyat`: counts dollar amounts that are not within 0.5% of any car price or any make, model or type minimum, maximum or mean.
- **Method A, RAG from class:** one text per car row, top 3 cars from ChromaDB, the prompt from the class Streamlit app.
- **Method B, RAG with summary documents:** the same rows plus 49 summary documents written with `groupby` and `agg` (per make, make-model, type, cylinders and leather seats: count, min, max, mean price, cheapest and most expensive car), top 5 documents.
- **Method C, reference multi-agent system:** planner, researcher and synthesizer with the reference's prompts.
- All answers are cached in `cevaplar.csv`, so the notebook runs again without calling the model.

## Results

| Method | Correct (10 questions) | Invented prices | Mean words |
|---|---|---|---|
| A: RAG from class | 2 | 0 | 29 |
| B: RAG with summaries | 7 | 0 | 16 |
| C: Reference multi-agent system | 2 | 7 | 577 |

## Key findings

- **All three methods answer the two "no" questions.** The difference appears on questions that need the whole stock.
- **RAG with 3 cars cannot count or compare.** A names a $16,998 Pontiac as the most expensive car (correct: Cadillac XLR-V8, $70,755) and gives a car's mileage, 48,976, as the number of convertibles. Its prices are real prices of other cars, so the invented price measure stays at 0, but they are attached to the wrong cars.
- **More agents did not add information.** The planner made 36 sub-questions (3 or 5 per question), many about discounts and financing. The researcher still saw the same kind of 3 cars, and the synthesizer produced long reports with 7 invented prices.
- **The comma-split parsing did not break in this run,** because no sub-question contained a comma.
- **Summary documents raised correct answers to 7.** The model still miscounted convertibles and Pontiacs (it said 5, the number of retrieved documents) and missed the cheapest wagon.
- **B's result is optimistic:** the summary groups were chosen knowing the questions.

## Files

| File | Content |
|---|---|
| `Car_Salesman_Agents.ipynb` | Notebook (English) |
| `Car_Salesman_Agents_TR.ipynb` | Notebook (Turkish) |
| `cars.xlsx` | Car stock data (804 rows) |
| `cevaplar.csv` | Cached model answers for all methods |
| `degerlendirme_sonuclari.csv` | Grading result for every method and question |

To call the model again, install Ollama, run `ollama pull qwen3:8b` and delete `cevaplar.csv`. No API key is needed. The ChromaDB folders (`cars_db`, `cars_db_ozet`) are rebuilt by the notebook.

## Tools

Python, pandas, NumPy, Matplotlib, ChromaDB, OpenAI client, Ollama (qwen3:8b)
