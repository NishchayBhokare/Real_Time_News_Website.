
# 📰 Real-Time News Website

A dynamic news website developed using **React.js and NewsAPI** that allows users to explore the latest news across multiple categories. The application integrates REST APIs to fetch news articles and implements infinite scrolling to provide a seamless browsing experience.

This project was developed during my college years to gain hands-on experience in frontend development, REST API integration, and React.js.

## 🚀 Key Features

- **Latest News Updates:** Fetches the latest news articles using NewsAPI.
- **Infinite Scrolling:** Dynamically loads 20 news articles per batch as the user scrolls down.
- **Category-Based Navigation:** Allows users to explore news across six different categories.
- **Dynamic Content Rendering:** Displays news articles dynamically using React.js.
- **REST API Integration:** Retrieves and processes news data from an external API.
- **User-Friendly Interface:** Provides a simple and intuitive news browsing experience.
- **Component-Based Architecture:** Utilizes reusable React components for better code maintainability.

## 📚 News Categories

The application provides news across the following categories:

| Category | Description |
| --- | --- |
| 💼 Business | Business and financial news |
| 🎬 Entertainment | Movies, celebrities and entertainment news |
| 🏥 Health | Healthcare and wellness updates |
| 🔬 Science | Scientific discoveries and research |
| 🏏 Sports | Latest sports news and updates |
| 💻 Technology | Technology news and innovations |

## 🛠️ Technology Stack

| Technology | Purpose |
| --- | --- |
| React.js | Frontend development |
| JavaScript | Application logic |
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| NewsAPI | News data provider |
| REST API | External data integration |

## ⚙️ How It Works

1. The user opens the news website and selects a news category.
2. The application sends an API request to NewsAPI.
3. The API returns the latest available news articles for the selected category.
4. React components dynamically render the received news articles.
5. As the user scrolls down, the application fetches the next batch of 20 articles.
6. Newly fetched articles are appended to the existing articles, providing a continuous browsing experience.

## 📦 Installation and Setup

### Prerequisites

- Node.js
- npm
- NewsAPI API Key

### Steps

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory.

3. Install the required dependencies:

   ```bash
   npm install
   ```

4. Generate an API key from [NewsAPI](https://newsapi.org/).

5. Configure the API key in the application.

6. Start the development server:

   ```bash
   npm start
   ```

7. Open the application in your browser:

   ```text
   http://localhost:3000
   ```

> Note: Do not commit your personal API key to GitHub.

## 🧠 Key Learnings

Through this project, I gained practical experience in:

- React.js and component-based architecture.
- REST API integration and asynchronous programming.
- State management in React.js.
- Dynamic rendering of API responses.
- Implementing infinite scrolling and API-based pagination.
- Building reusable and maintainable frontend components.
- Handling external data in web applications.

## 🔮 Future Enhancements

- Search functionality for news articles.
- Dark mode support.
- Bookmarking and saving favourite articles.
- Country-based news filtering.
- Improved loading and error-handling mechanisms.
- Personalized news recommendations.

## 👨‍💻 Author

**Nishchay Bhokare**

Software Developer passionate about web development, problem-solving, and building scalable applications.

## 🙏 Acknowledgements

- [React.js](https://react.dev/) – Frontend library.
- [NewsAPI](https://newsapi.org/) – News data provider.


⭐ If you find this project useful, consider giving this repository a star!
