## Research Aim : 
Leverage key words associated to each database publication to understand the trends in databases contents and topic over time.

## Research questions: 

1. What are the 5 most common key-words associated to old databases (published more than 20 years ago), databases published 20 to 10 years ago, and recent databases (published in the last 10 years)?

**Hypothesis** : The 5 most common key words in databases from more than 20 years ago will be wholly different from the databases from the databases 20 years ago to now, while recent databases and those from 20 to 10 years ago will share a majority of their 5 most common key words.

**Methods** : Number of most commonly used words in database set in all time periods.

**Potential visualizations**: Occurrence bar graph from all three time periods overlaid.

2. When are the first databases using "DNA", "COVID" and "Protein" published and what is the evolution over time of this key word?

**Hypothesis** : Volume of "DNA" and "Protein" keywords will see slight increase from older databases to databases from 20 to 10 years ago and will see a major increase along with the introduction of a "COVID" keyword in recent databases.

**Methods** : Volume of "DNA", "Protein", and "COVID" keyword occurrence over the three time periods.

**Potential visualizations**: Occurrence volume over time graph of key words to represent the spike in recent years.

3. What is the proportion available vs unavailable databases using "Human", "Mice" and "Bacteria" as key-word?

**Hypothesis** : Data bases using "Human", "Mice" and "Bacteria" as keywords will have the same rate of availability as databases not using these as key-words.

**Methods** : Proportion of available and unavailable databases using "Human", "Mice" and "Bacteria" as key-word and those without.

**Potential visualizations**: None

## Dataset description:

31632 entries (1 entry per database and keywords), each database can have several entries according to the number of keywords associated with that database. Additionally, in tab 2, the complete list of keywords included is available. Excluded the Databases never online.


## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- Keywords : Keyword associated to the database
