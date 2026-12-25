# Rozmarra: Pakistan daily life

"Rozmarra" (روزمرہ) means "everyday" in Urdu. This Claude plugin has 33 skills that answer everyday questions about Pakistan, from an electricity bill estimate to an article of the Constitution.

## How it works

Each skill is a Markdown file with facts, tables and steps. Claude opens the skill that fits the question, reads the table and does the arithmetic. There are no scripts, no servers, no accounts and no keys.

The skills hold reference data, not live data. Figures that change show the date they were checked, or are marked as older estimates. For these, the skills name the official website or helpline where you can confirm.

## Try it

- "My home is unprotected and used 250 units with a 2 kW load. Estimate my electricity bill."
- "My salary is Rs 150,000 a month. How much income tax do I pay in 2026-27?"
- "Do I need a visa for Azerbaijan on a Pakistani passport?"
- "What does Article 25A of the Constitution say?"
- "Write 45,075 rupees in Urdu words for a cheque."

## Skills

### Money and bills

- **pakistan-tax-calculator**: Calculates income tax in Pakistan for salaried people, businesses and freelancers for tax years 2024-25 to 2026-27, with slabs, surcharge, common withholding rates and filing dates.
- **electricity-calculator**: Estimates a home electricity bill in Pakistan from units used, with the 2026 NEPRA slabs, fixed charges, protected and unprotected rates, surcharges and GST.
- **utility-bills**: Explains how to view and pay an electricity or gas bill in Pakistan: which company serves an area, which number to use, and the official bill page.
- **vehicle-tax**: Calculates Punjab token tax and the income tax collected with it for cars and motorcycles in 2026-27, and directs other provinces to their Excise office.
- **zakat-calculator**: Calculates zakat (2.5%) in Pakistani rupees from gold, silver, cash, business stock, investments and debts, using the silver nisab.
- **qurbani-calculator**: Calculates qurbani shares, cost per share and expected meat, and lists the rules on age, health and timing of the animal.
- **pakistan-sim-packages**: Lists checked mobile bundles in Pakistan (Jazz, Telenor, Zong, Ufone) with data, minutes, price, validity and activation code, and compares cost per GB.
- **pakistan-isps**: Compares home internet providers in Pakistan by city, type, speed and price, with helplines.

### Documents and law

- **passport-tracking**: Explains how to track a Pakistani passport application, e-Passport fees, documents, renewal and the main passport offices.
- **pakistan-visa**: Tells holders of an ordinary Pakistani passport which countries are visa-free, give a visa on arrival or an e-visa, or need a visa in advance.
- **cnic-calculator**: Explains the structure of a Pakistani CNIC number: format check, region from the first digits, and gender from the last digit.
- **pta-imei-check**: Checks whether an IMEI number is valid, explains PTA (DIRBS) phone status, and gives the steps to register a phone in Pakistan.
- **secp-company**: Explains company registration in Pakistan with SECP: company types, documents, steps, timeline and indicative fees.
- **nikah-calculator**: Calculates Mehr-e-Fatimi and minimum mehr in rupees from the silver rate, lists nikah registration documents, and gives rough wedding cost ranges by city.
- **pakistan-courts**: Explains the court system of Pakistan after the 27th Amendment: which court hears what, High Court benches, special courts and bar councils.
- **pakistan-constitution**: Looks up articles and amendments of the 1973 Constitution of Pakistan, updated to the 27th Amendment: every article title, plain summaries of key articles, and fundamental rights.

### Places and contacts

- **emergency-numbers**: Gives emergency and helpline numbers for Pakistan: police, rescue, ambulance, fire, gas leaks, women and child protection, cybercrime and utilities.
- **postal-codes**: Finds Pakistan postal codes for main post offices in cities and towns, and for areas of Lahore, Karachi, Islamabad, Peshawar and Quetta.
- **pakistan-phone-codes**: Finds landline area codes for cities in Pakistan, identifies the original network of a mobile prefix, and shows how to write numbers with +92.
- **pakistan-provinces**: Lists the provinces, territories and districts of Pakistan with capital, area, headquarters and population.
- **pakistan-census**: Gives population figures from the 2023 census of Pakistan: national total, provinces, density and more than 100 cities.
- **pakistan-radio**: Lists well-known FM radio networks in Pakistan with their usual frequency, cities and type of programme.

### Study

- **hec-info**: Looks up universities in Pakistan by name, province, public or private sector and subject focus, and explains how to confirm HEC recognition.
- **pakistan-universities-ranking**: Gives the QS World University Rankings 2027 position of universities in Pakistan, with city, sector and founding year, and compares two universities fairly.

### Culture, language and history

- **urdu-tools**: Converts Roman Urdu to Urdu script, writes numbers and rupee amounts in Urdu words or Urdu digits, and counts words in Urdu text.
- **urdu-dictionary**: Gives everyday Urdu words and phrases with Urdu script, Roman pronunciation and English meaning, for travellers and beginners.
- **urdu-proverbs**: Finds Urdu proverbs (kahawatein) and idioms (muhavare) by meaning, topic or wording, with Urdu script, Roman Urdu, English meaning and examples.
- **pakistan-recipes**: Gives 42 traditional Pakistani recipes with ingredients, steps, times and servings, from biryani and nihari to kheer and chai.
- **pakistan-holidays**: Lists public and optional holidays in Pakistan for 2026 and 2027, including the expected Eid, Ashura and Eid Milad dates.
- **hajj-umrah-guide**: Guides pilgrims from Pakistan through Umrah and Hajj step by step, with duas, a packing list, documents, the government scheme and rough costs.
- **pakistan-history**: Gives a dated timeline of Pakistan from 1906 to 2025 and lists of its governors-general, presidents and prime ministers.
- **pakistan-army-ranks**: Lists the ranks of the Pakistan Army, Navy and Air Force in order, with equivalent ranks across the three services.
- **pakistan-flags-symbols**: Explains the flag, state emblem and national symbols of Pakistan, such as the national animal, bird, flower, tree, fruit, sport and poet, plus facts about the anthem.

## Limits

- Tax, legal, company and visa answers are general information, not professional advice. Confirm with FBR, SECP, a lawyer or the embassy.
- Zakat, qurbani, nikah and pilgrimage answers follow common Hanafi practice. They are not a fatwa.
- This is an independent project. It is not connected with the Government of Pakistan, NADRA, PTA, FBR or any company named in it.

## Privacy

The plugin collects no data, stores nothing and sends nothing anywhere. It has no code that could. Your questions go only to Claude, under the terms of your own Claude account. No skill needs a full CNIC, passport number or password, so please do not type them.

## Help and corrections

- Wrong or old fact: open an issue at https://github.com/mzaeemkhan/pakistan-rozmarra/issues with a link to the correct source.
- Security problem: use "Report a vulnerability" in the Security tab of the repository.

## License

MIT. See LICENSE. Facts come from public sources, named in the skills that hold figures or official data. Tables taken from Wikipedia (districts, cities, visa rules) are available under CC BY-SA 4.0.
