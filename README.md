<div align="center">
  
  ![GitHub repo size](https://img.shields.io/github/repo-size/codewithsadee/gamics)
  ![GitHub stars](https://img.shields.io/github/stars/codewithsadee/gamics?style=social)
  ![GitHub forks](https://img.shields.io/github/forks/codewithsadee/gamics?style=social)
[![Twitter Follow](https://img.shields.io/twitter/follow/codewithsadee_?style=social)](https://twitter.com/intent/follow?screen_name=codewithsadee_)
  [![YouTube Video Views](https://img.shields.io/youtube/views/VJKx9uLEpaU?style=social)](https://youtu.be/VJKx9uLEpaU)

  <br />
  <br />

  <h2 align="center">Gamics - Gaming website</h2>

  Gamics is a fully responsive gaming website, <br />Responsive for all devices, build using HTML, CSS, and JavaScript.

  <a href="https://codewithsadee.github.io/gamics/"><strong>➥ Live Demo</strong></a>

</div>

<br />

### Demo Screeshots

![Gamics Desktop Demo](./readme-images/desktop.png "Desktop Demo")

### Prerequisites

Before you begin, ensure you have met the following requirements:

* [Git](https://git-scm.com/downloads "Download Git") must be installed on your operating system.

### Run Locally

To run **Gamics** locally, run this command on your git bash:

Linux and macOS:

```bash
sudo git clone https://github.com/codewithsadee/gamics.git
```

Windows:

```bash
git clone https://github.com/codewithsadee/gamics.git
```

### Contact

If you want to contact with me you can reach me at [Twitter](https://www.twitter.com/codewithsadee).

### License

This project is **free to use** and does not contains any license.
# StapuBox Chess Web Application

## Overview
StapuBox Chess is a modern web application for chess enthusiasts, featuring:
- A visually rich homepage with hero banners, major league logos, and latest chess events
- A dynamic Tournaments Calendar displaying all major chess tournaments for 2025
- Live match section for streaming or showcasing ongoing games
- Sports menu for easy navigation between different games (Chess, Basketball, Cricket, Football)
- Responsive design and custom styles for an engaging user experience

## Features
- **Latest Chess Events:** Highlights upcoming, current, and past chess tournaments with images and details
- **Tournaments Calendar:** All major chess tournaments for 2025 shown in stylish cards/boxes, including images, dates, levels, and summaries
- **Live Match:** Section for embedding or linking to live chess matches
- **Navigation:** Left vertical sports menu for switching between sports pages
- **Modern UI:** Uses custom CSS and Google Fonts for a sleek look

## Project Structure
```
Chess/
├── assets/
│   ├── chess_images/
│   ├── css/
│   ├── images/
│   └── js/
├── backend/
│   └── Db/
│       ├── chess.db
│       └── chess.sql
├── chess-style.css
├── index.html
├── README.md
```

## How to Run
1. Clone or download the repository
2. Open `index.html` in your browser
3. All assets are local; no build step required

## API Endpoints & Data Fetching

Chess EndPoints:
- Upcoming tournaments: `https://try-sajaljha.app.n8n.cloud/webhook/chesscom-upcoming`
- Current tournaments: `https://try-sajaljha.app.n8n.cloud/webhook/chesscom-current`
- Past tournaments: `https://try-sajaljha.app.n8n.cloud/webhook/chesscom-past`

**Note:**
Use Postman or run the request via JS/Python on the server side. Making the request directly in the browser will result in a timeout.

## Video Presentation

Watch the project walkthrough here: [https://youtu.be/RgxImw_OmWc](https://youtu.be/RgxImw_OmWc)

## Customization
- To update tournaments, edit the Tournaments Calendar section in `index.html`
- Images and styles can be changed in the `assets` folder
- For backend/database integration, see `backend/Db/chess.sql` and `chess.db`

## Credits
- Chess images and tournament data from chess.com
- UI inspired by modern gaming and sports websites

## License
This project is for educational and demonstration purposes.
