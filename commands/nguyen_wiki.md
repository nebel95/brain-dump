Search my personal knowledge base at ~/brain-dump and answer the following question:

$ARGUMENTS

## Instructions

1. Search for relevant content:
   ```bash
   cd ~/brain-dump && qmd query "$ARGUMENTS" --collection wiki
   ```
2. Also try a keyword search if the query contains specific terms:
   ```bash
   cd ~/brain-dump && qmd search "$ARGUMENTS" --collection wiki
   ```
3. Read the top-matching wiki pages (and raw sources if needed for more detail).
4. Synthesize a concise answer with citations to specific wiki page filenames.
5. If the wiki has no relevant content, say so clearly — do not fabricate an answer from general knowledge.
6. If the answer would be valuable to preserve, suggest filing it back into the wiki by running this project with the brain-dump directory.
