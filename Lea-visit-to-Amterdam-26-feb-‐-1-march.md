Plan for consistency test
1. Create a test that downloads 3 participants from 3 datasets and processes them. 
1. Compare result with the reference results, which are manually preprocessed files with **HALFpipe 1.2.2**. Generate a consistency metric. 
1. Add a GitHub Actions workflow that runs this on every push to `main` with a criterion for success