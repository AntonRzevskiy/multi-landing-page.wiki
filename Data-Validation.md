### Track::is_valid_data()

This feature is only available for meta tags. Receives as parameters:

1. _Post-ID_
2. _New data_
3. _Old data_

The function has two goals. Check the data before saving to the database and while editing the post. Verification during editing exists to show the user the erroneousness of the previous input. Check during save opposite, a very important stage. During its execution, you can interrupt this process.