
--> Job Posting Analyzer

A small tool that reads a job posting and compares it with a candidate profile using an LLM. It was built while learning LLM engineering (week 1 of Ed Donner's LLM Engineering course) and adapted into a practical job-search helper. It works with a local model (Ollama) or with an OpenAI model, and it comes with a hand-checked evaluation of where the models fail.

--> What it does

Given the text (or the URL) of a job posting and a private profile file, the tool asks a model to write a short analysis with these sections:

1. Role snapshot (title, company, location, seniority, remote or on-site)
2. Must-have and nice-to-have requirements
3. Languages, visa, relocation and salary, only what the posting states
4. Fit with the candidate: matched skills, honest gaps, and a low, medium or high fit
5. Three interview questions to prepare

The output language is set in one variable (`OUTPUT_LANGUAGE`). Technical terms and job titles stay in English.


--> How it works

posting (pasted text or URL)
        |
        v
page text  <-- fetch_website_contents (course helper, URL input only)
        |
        v
messages_for: system prompt + candidate profile + posting text
        |
        v
chat completion (local Ollama model or OpenAI model)
        |
        v
analysis shown as markdown in the notebook



--> What I changed compared to the course code

The course notebook summarizes a website with a snarky tone. I kept its structure (`messages_for`, `summarize`, `display_summary`) and changed these parts:

- New purpose: the assistant acts as a careful career assistant instead of a snarky summarizer.
- Honesty rules in the system prompt:** use only facts from the posting or the profile, write "not stated" when information is missing, never copy posting requirements into the matched skills, and answer "No job posting found" when the input is not a real posting.
- Candidate profile: a private `my_profile.txt` is added to every request so the model can compare the posting with a real profile.
- Pasted text input: some job sites block automated readers (the first site I tried returned only a bot-check page with 59 characters). I added `summarize_text` and `display_summary_text`, which take the posting text directly.
- Input guards: the notebook does not call the model when the pasted text is still the placeholder or shorter than 500 characters, and the URL path stops when the fetched page is shorter than 500 characters.
- Local model support: the OpenAI API is not available from my location, so I point the same OpenAI client at a local Ollama serve (`base_url="http://localhost:11434/v1"`). Only the client line and the model name change, so the code also works with OpenAI.

--> Project files:

| File                               | Purpose 
----------------------------------------------------------------------------------------
| `job_posting_analyzer.ipynb`       | The notebook with all steps 
| `scraper.py`                       | URL text fetcher from the course (see Attribution) 
| `LICENSE-ed-donner.txt`            | License of the course repository 
| `my_profile.txt`                   | Private candidate profile (not uploaded) 
| `.env`                             | Optional API key for OpenAI use (not uploaded) 


--> Setup

1. Create the course environment with `uv` as shown in the course, or any Python environment with`openai` and `ipython`.
2. Local model: install Ollama (ollama.com), then run `ollama pull llama3.2`.
   OpenAI: put `OPENAI_API_KEY=...` in a `.env` file and use `OpenAI()` without `base_url`.
3. Create `my_profile.txt` with your education, skills (with honest levels), languages,target roles and location preferences.
4. Open the notebook, select the Python environment, and run the cells from the top.


--> Usage

- Pasted text (works everywhere):** paste the posting into `posting_text`, then run the guard cell.
- URL (only for sites that allow automated reading):** call `display_summary(url)`.


--> Evaluation

I checked every claim of the model against the posting by hand. I used two job postings and two models:
an OpenAI model and the small local model `llama3.2` (Ollama). The postings are not copied into this repository.


--> Posting A: Senior LLM Engineer at 21strategies (Hallbergmoos, Germany)

I chose a senior role on purpose, expecting a low fit. Correct rating: low.

| Check              | Posting says             | OpenAI model       | Local `llama3.2` 
----------------------------------------------------------------------------------------------------------------------
| Salary             | EUR 85-100K              | Correct            | Correct 
| Location           | Hallbergmoos, hybrid     | Correct            | Correct 
| Experience         | 5+ years with LLMs       | Correct            | Correct 
| German             | Very good German         | Correct            | Wrong ("Languages: not stated") 
| Work permit        | Valid permit for Germany | Correct            | Correct 
| Security clearance | Suitability required     | Correct            | Missing 
| Invented skills    | None expected            | None found         | Yes: posting requirements listed as my skills 
| Fit rating         | Low                      | Low                | High (wrong) 

The OpenAI model matched 7 of 7 checks and the local model 4 of 7.
One detail: the text I pasted from the page also contained a paragraph about a different role (a Senior Data Analyst). The local model picked it up and wrote a fit for two roles. This is noise in my input, not an invented role, but it shows that pasted text should be cleaned first.


--> Posting B: Research role at Capital One (PhD preferred)

Only the local model was run, with an improved system prompt. Correct rating: low.

| Check                  | Posting says                      | Local `llama3.2` 
-----------------------------------------------------------------------------------------------------------
| Location               | Not stated                        | Wrong (invented Italy) 
| Languages              | Not stated                        | Wrong (copied from my profile) 
| Must-have              | Degree + 2 years applied research | Wrong (listed preferred items as required) 
| Matched skills         | Research-level deep learning      | Wrong (unrelated profile skills) 
| Gaps                   | Many                              | Incomplete (only one) 
| Fit rating             | Low                               | Wrong (High) 


--> Findings

- The small local model does not reliably separate the posting from the profile. It copied profile facts into posting sections, invented a location, and gave an optimistic fit twice.
- Stricter instructions in the system prompt did not fix this for the small model.
- The hand check caught all of these errors. Without it, the tool would have given false confidence.
- The OpenAI model followed the honesty rules well in the one posting where it was tested.
- One earlier mistake of mine: I passed a URL string to the text function and the model invented a complete job. This led to the input guards listed above.

--> Limitations

- Some sites (for example bot-protected job boards) block automated reading. LinkedIn also requires a login, so the posting text must be pasted by hand. Please respect each site's terms of service.
- The course `scraper.py` returns only the first 2,000 characters of a page, so a long posting can lose its requirements section. Pasting the text avoids this limit.
- Small local models can make serious mistakes. The output is a starting point and must be checked against the original posting.
- The result depends on how complete and honest the profile file is. A model does not infer skills from a degree title, so relevant courses and projects should be listed explicitly.
- Local models are slow on a computer without a strong GPU.

--> Next steps

- Compare a larger local model (for example `qwen2.5:7b` or `llama3.1:8b`) on the same two postings.
- Split the task in two steps: first extract the posting's requirements as a list, then compare that list with the profile.
- Ask for a fixed JSON output (requirements, matched, gaps) and check it with code instead of by eye.
- Add explicit NLP and software-engineering coursework to the profile and compare the fit before and after.
- Save each analysis as a markdown report.

--> Attribution

`scraper.py` is taken from Ed Donner's LLM Engineering course (https://github.com/ed-donner/llm_engineering), Copyright (c) 2024 Ed Donner, and is used under the MIT License (see `LICENSE-ed-donner.txt`). The prompts, the profile comparison, the pasted-text path, the input guards, the local model setup and the evaluation are my own work.

--> Privacy

`my_profile.txt`, `.env` and generated reports are never uploaded (see `.gitignore`). With a local model, the profile stays on my computer. With the OpenAI API, the profile text is sent to the API with each request, so it should not contain private contact details.