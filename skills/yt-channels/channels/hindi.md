# Writing in Hindi for these channels

## Script

- Rahul reads Devanagari more comfortably than romanised Hinglish. **Every Hindi script is written in
  Devanagari**, including the English words he actually says: फ्रॉड, ऐप, लिंक, अकाउंट, वीडियो कॉल.
- Acronyms people know in Latin letters stay in Latin letters: UPI, OTP, KYC, AI, SIM, APK.
- Write the Hindi people speak, not textbook Hindi. "धोखाधड़ी" is fine in a title; in speech
  "फ्रॉड" or "ठगी" is often what people actually say. When unsure, ask which he uses.
- Short sentences. Hindi postpositions make sentences longer to say than they look.

## Titles and thumbnails

- Titles in Devanagari, acronyms in Latin.
- Thumbnail text: three words maximum, Devanagari or a single Latin acronym. Devanagari needs a
  bolder weight and more size than Latin text to stay readable at feed size - check at feed size.
- Search: Indian viewers search in Hindi, in Hinglish (romanised) and in English. A Devanagari title
  can carry one English or Latin keyword (UPI, OTP, the app's name) so the video matches all three.
  The description should cover the romanised and English spellings of the main query.

## What the Python tools can judge in Hindi

This fork taught the tools to read Devanagari (the original only tokenised a-z):

- `title.py` - measures length in visible characters rather than code points, checks Hindi hype words,
  and compares title and thumbnail words in Hindi. Length limits are approximate for Devanagari.
- `hookscore.py` - has Hindi word lists for "you" (आप...), stakes (नुकसान, ठगी...), curiosity
  (क्यों, कैसे...) and filler. **It was calibrated on English hooks only.** In Hindi treat the
  panel as a checklist of the five properties, never as a score to optimise.
- `deadair.py` - knows Hindi filler (मतलब, तो, बस, यानी...) and detects retakes in Devanagari.
- `chapters.py` - finds topic shifts in Devanagari transcripts.

The formula classifier (`hooks.json` patterns, used by `hookscore.py` and `swipe.py`) still only
matches English wording. For a Hindi hook or title it will often say "Unclassified" - name the
formula by judgement instead and say that is what you did.
