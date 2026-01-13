# AI-TASK-3-RECOMMENDATION-SYSTEM
# Task 4: Recommendation System (Content-Based Filtering)
# Pure Python version (No external libraries)

# Movie dataset
movies = [
    {"id": 1, "title": "Avengers", "genre": ["action", "sci-fi", "superhero"]},
    {"id": 2, "title": "Iron Man", "genre": ["action", "sci-fi", "superhero"]},
    {"id": 3, "title": "Titanic", "genre": ["romance", "drama"]},
    {"id": 4, "title": "The Notebook", "genre": ["romance", "drama"]},
    {"id": 5, "title": "Interstellar", "genre": ["sci-fi", "drama", "space"]},
    {"id": 6, "title": "Inception", "genre": ["sci-fi", "action", "thriller"]}
]

# Similarity function (Jaccard Similarity)
def similarity(movie1, movie2):
    set1 = set(movie1)
    set2 = set(movie2)
    return len(set1 & set2) / len(set1 | set2)

# Recommendation function
def recommend(movie_title):
    selected_movie = None

    for movie in movies:
        if movie["title"].lower() == movie_title.lower():
            selected_movie = movie
            break

    if not selected_movie:
        print("Movie not found!")
        return

    scores = []
    for movie in movies:
        if movie != selected_movie:
            score = similarity(selected_movie["genre"], movie["genre"])
            scores.append((movie["title"], score))

    scores.sort(key=lambda x: x[1], reverse=True)

    print(f"\nRecommendations for '{movie_title}':")
    for title, score in scores[:3]:
        print("-", title)

# Main Program
print("Available Movies:")
for movie in movies:
    print("-", movie["title"])

choice = input("\nEnter a movie name: ")
recommend(choice)
