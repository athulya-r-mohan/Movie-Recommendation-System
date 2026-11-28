Movie Recommendation System
A Python-based movie recommendation project developed as part of a Data Science course. The project explores movie and user-rating data and implements two recommendation approaches: genre-based popularity recommendations and content-based recommendations using TF-IDF and cosine similarity.
Project Overview
This notebook works with movie metadata and user ratings to recommend movies in two ways:
1. Popularity-Based Recommendation – recommends highly rated movies within a selected genre, subject to a minimum number of ratings.
2. Content-Based Recommendation – finds movies with similar genre information using TF-IDF feature vectors and cosine similarity.
The notebook also includes an interactive interface built with ipywidgets so users can choose a genre or enter a movie title and request recommendations.
Dataset
The project uses two CSV datasets downloaded from Kaggle:
File	Description	Columns used
movies.csv	Movie information, including title and genres	movieId, title, genres
ratings.csv	User ratings for movies	userId, movieId, rating, timestamp
The notebook's initial data inspection shows:
- movies.csv: 10,329 rows and 3 columns.
- ratings.csv: 105,339 rows and 4 columns.
The original Kaggle dataset page/link was not included in the notebook. Add the exact Kaggle URL here if you have it.
Technologies and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn (TfidfVectorizer, cosine_similarity)
- IPyWidgets
Recommendation Methods
1. Popularity-Based Recommendation
- Movie genres are split into individual genre values.
- The movie data is expanded so each movie-genre combination can be analysed.
- Movie information is merged with the ratings dataset using movieId.
- Movies are grouped by genre and title.
- The average rating and number of ratings are calculated for each movie within each genre.
- Recommendations are filtered using a minimum rating-count threshold and sorted by average rating.
- The user can select a genre, minimum number of ratings, and number of recommendations.
2. Content-Based Recommendation
- Genres associated with each movie are combined into a text feature.
- TfidfVectorizer converts the genre text into numerical feature vectors. The notebook uses word analysis, n-grams from 1 to 3, and English stop-word removal.
- Cosine similarity is calculated between movie vectors.
- When a movie title is provided, the system finds movies with the most similar genre vectors and returns the requested number of recommendations.
Note: The content-based approach in this notebook uses movie genres as its features; it does not use plot descriptions, actors, directors, or user-profile similarity.
Interactive Interface
The notebook creates two interactive tabs using ipywidgets:
- Popularity-based recommendations: choose a genre, minimum review count, and number of recommendations.
- Content-based recommendations: enter a movie title and choose how many similar movies to display.
Project Structure
Keep the files arranged like this:
Movie-Recommendation-System/
│
├── movie recommendation.ipynb
├── movies.csv
├── ratings.csv
├── Screenshot (1).png
├── Screenshot (2).png
├── ...
└── Screenshot (11).png
The screenshot filenames above reflect the files listed in the project folder. If you use different names or keep screenshots in a separate folder, update this structure accordingly.
How to Run
1. Clone or download this repository.
2. Make sure movie recommendation.ipynb, movies.csv, and ratings.csv are in the locations expected by the notebook.
3. Install the required libraries:
   pip install pandas numpy matplotlib scikit-learn ipywidgets jupyter
4. Start Jupyter Notebook:
   jupyter notebook
5. Open movie recommendation.ipynb and run the cells in order.
Important: Update the dataset file paths
The notebook currently reads the CSV files using an absolute Windows path from the original development computer. For the project to run on another computer, change the dataset-loading cell to use relative paths:
ratings = pd.read_csv("movie recommendation system python/ratings.csv")
movies = pd.read_csv("movie recommendation system python/movies.csv")
If you move movies.csv and ratings.csv into the same folder as the notebook, use:
ratings = pd.read_csv("ratings.csv")
movies = pd.read_csv("movies.csv")
Choose the version that matches your repository folder structure.
Screenshots
Add or keep the project screenshots in the repository to show the notebook analysis and recommendation outputs. You can embed selected screenshots here using Markdown, for example:
![Recommendation output](Screenshot%20(1).png)
Replace the example filename with the screenshot you want to display.
Learning Outcomes
- Explored and analysed movie metadata and user-rating data using Pandas.
- Prepared genre data for genre-wise analysis.
- Calculated average movie ratings and rating counts.
- Built a genre-based popularity recommendation method.
- Applied TF-IDF vectorization and cosine similarity for content-based recommendations.
- Created an interactive recommendation interface with IPyWidgets.
