# WhatsApp Chat Communication Analyzer

**Student:** Jinu J Chandran\
**Batch:** Data Analytics December Batch\
**Project date:** 24 December 2026

## Overview

WhatsApp Chat Communication Analyzer is a Python notebook project that analyses an exported WhatsApp
group conversation. It uses a custom message parser, basic numerical
analysis and transparent rule-based classifications to explore how
participants communicate in a group.

The project examines: - Participation and message volume - Average
message length - Consecutive-message bursts - Night-time messaging -
Uppercase and high-exclamation messages - Questions - Selected caring
and humour expressions - Eight communication archetypes

The archetypes are playful, rule-based summaries of observable chat
behaviour. They are **not** psychological assessments or definitive
descriptions of anyone's personality.

## Project structure

Keep the notebook and dataset arranged like this:

``` text
GroupDNA/
│
├── GroupDNA_Jinu.ipynb
│
└── dataset/
    └── hostel_bois.txt
```

The notebook expects the exported WhatsApp text file at:

``` text
dataset/hostel_bois.txt
```

If your file is stored elsewhere, update `CHAT_FILE` in the
configuration cell.

## Requirements

-   Python 3
-   Jupyter Notebook support (for example, VS Code with the Jupyter
    extension)
-   NumPy

The notebook uses Python's standard `datetime` module and NumPy. It does
not depend on pandas, regular expressions, plotting libraries,
machine-learning libraries, or a pre-built WhatsApp analysis package.

Install NumPy if it is not already available:

``` bash
python -m pip install numpy
```

## How to run

1.  Export the WhatsApp group conversation as a **text file** (`.txt`).
2.  Place the exported file at `dataset/chat.txt`.
3.  Open `GroupDNA_Jinu.ipynb` in VS Code or Jupyter.
4.  Make sure NumPy is installed in the active Python environment.
5.  Choose **Restart Kernel and Run All**.
6.  Review the parsing summary, group statistics, participant profiles,
    archetype results and validation output.

Run the notebook from top to bottom. This ensures that all functions and
variables are created in the correct order.

## How the analysis works

### 1. Message parsing

The notebook recognises WhatsApp entries using the timestamp formats
configured in the first section. It joins continuation lines to the
message they belong to and separates participant messages from system
entries.

The parser reports counts such as total lines, timestamped entries,
valid messages, system entries, malformed entries and continuation
lines.

### 2. Message-level feature extraction

For each valid participant message, the notebook calculates selected
features, including: - Word count - Whether the message is entirely
uppercase (with a minimum length check) - Number of exclamation marks -
Whether the message ends with a question mark - Matches against the
configured caring vocabulary - Matches against the configured humour
vocabulary

The processed records retain these features and the timestamp, rather
than the original message body.

### 3. Participant-level analysis

Messages are grouped by anonymous participant labels. The notebook
calculates message totals, participation share, average words per
message, night-message percentage, question percentage, dramatic-message
percentage, caring-keyword count, humour-message percentage, active
days, silent days and average consecutive-message burst length.

A burst is a run of consecutive messages from the same participant. The
average burst length includes single-message bursts.

### 4. Group-level statistics

The notebook reports the number of participants and messages, average
messages per participant, highest and lowest message counts, and the
group-wide average words per message.

The group-wide average is calculated as total words divided by total
messages. This weights each message equally rather than averaging
participants' individual averages.

### 5. Vocabulary exploration

An optional vocabulary exploration step counts word forms from the
exported chat. It prints the number of distinct word forms but does not
print the individual terms in the notebook output.

This frequency list is exploratory. It may contain participant names
mentioned in messages, forwarded text, links and other
non-conversational content. Word frequency alone is not used to decide
whether a term is caring or humorous.

### 6. Communication archetypes

The notebook uses the following project-defined rules:

  -----------------------------------------------------------------------
  Archetype                           Classification rule
  ----------------------------------- -----------------------------------
  **The Spammer**                     Average consecutive-message burst
                                      length is greater than 3.

  **The Group Mom**                   Highest non-zero total of
                                      caring-keyword occurrences. Ties
                                      are retained.

  **The Night Owl**                   More than 60% of the participant's
                                      messages are sent from 23:00
                                      through 04:59.

  **The Storyteller**                 Average message length is greater
                                      than 30 words.

  **The Drama Queen**                 More than 30% of messages are
                                      entirely uppercase (at least 3
                                      characters) or contain at least two
                                      exclamation marks.

  **The Ghost**                       Silent on more than 60% of calendar
                                      days in the full observation
                                      period.

  **The Comedian**                    Highest non-zero percentage of
                                      messages containing at least one
                                      configured humour term. Ties are
                                      retained.

  **The Question Master**             More than 25% of messages end with
                                      a question mark.
  -----------------------------------------------------------------------

A participant can receive more than one archetype, or none. Comparative
categories (Group Mom and Comedian) use the highest non-zero score
rather than a fixed threshold.

## Keyword configuration

The caring and humour vocabularies are explicitly configured near the
top of the notebook in `CARING_TERMS` and `COMEDY_TERMS`.

They are initial, manually selected keyword lists. Some
expressions---especially Manglish slang---can have different meanings
depending on context. The matching is literal and does not understand
sarcasm, intent or surrounding conversation.

The Group Mom calculation counts matched keyword occurrences.
Overlapping terms can both contribute to the total; for example,
`take care` also contains `care`.

The Comedian calculation counts messages containing at least one humour
term. It measures the percentage of messages with a match, not the total
number of humour-word occurrences.

## Privacy

-   Participant names are replaced with labels such as `Member 01` after
    parsing.
-   The processed `chat_records` do not retain the original message
    text.
-   The original `dataset/chat.txt` file remains on disk and should be
    treated as private.
-   The vocabulary exploration step reads the export again to calculate
    word frequencies. It does not print the individual words, but the
    resulting frequency dictionary exists in the notebook's memory while
    the kernel is running.
-   Do not publish or share the original chat export without the group's
    permission. Review notebook outputs before sharing them, since
    participant activity statistics can still be identifying within a
    group.

Anonymising names in the processed records does not anonymise the
original export or guarantee that all outputs are impossible to link
back to participants.

## Validation and interpretation

The notebook includes: - A data-integrity validation section that
compares message-level totals with participant aggregates, checks
required fields, checks chronological order and verifies that raw
message-body fields are not retained. - A keyword detection audit that
reports how often configured terms are matched. - A Ghost comparison
that contrasts the original calendar-day definition with silence
measured across days when the group had at least one message.

A successful validation run indicates that the checked calculations are
internally consistent. It does not prove that every message was
interpreted perfectly or that the keyword classifications capture the
intended meaning.

Percentages and averages based on very few messages may be unstable. The
Ghost classification can also be affected by long periods when the
entire group was inactive.

## Limitations and possible future improvements

-   The parser supports only the timestamp formats listed in the
    notebook.
-   Keyword matching is literal and context-independent.
-   Manglish expressions may be ambiguous and should be reviewed with
    knowledge of the group's language and usage.
-   Forwarded messages, links, system-like text and unusual export
    formats may affect word counts or vocabulary exploration.
-   The archetype thresholds are project choices, not scientifically
    validated personality measures.
-   Small participant samples can produce misleading averages and
    percentages.

Possible future improvements include expanding the keyword lists through
careful contextual review, adding more export-format tests, and
reporting sample sizes alongside every participant-level percentage.

## Troubleshooting

**The notebook says the chat file cannot be found**

-   Check that the file is named `chat.txt`.
-   Check that it is inside the `dataset` folder.
-   Check that the folder is in the same working directory from which
    the notebook is being run.
-   Alternatively, change `CHAT_FILE` to the correct relative or
    absolute path.

**NumPy cannot be imported**

Install NumPy in the same Python environment selected by the notebook
kernel:

``` bash
python -m pip install numpy
```

**Results look different after reopening the notebook**

Use **Restart Kernel and Run All**. Do not run later cells before
earlier setup and processing cells.

**Some messages are missing or counted as malformed**

Check whether the WhatsApp export uses a timestamp format that appears
in `TIMESTAMP_LAYOUTS` in the configuration section.

------------------------------------------------------------------------

**Project:** GroupDNA --- WhatsApp Group Communication Analyzer\
**Implementation:** Python notebook using custom parsing, feature
extraction, aggregation and rule-based analysis.
