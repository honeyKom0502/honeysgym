# honeysgym
#Honey's Gym Website - A modern, responsive fitness website built with HTML and CSS.  Includes membership form, navbar, and attractive layout.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Honey's Gym</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">

  <style>
    /* Global Reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Poppins', sans-serif;
      color: white;
      background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)),
                  url('img.jpg') no-repeat center center/cover;
      height: 100vh;
      overflow-x: hidden;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 25px 70px;
      position: relative;
    }

    /* Logo Section */
    .left {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .left img {
      width: 70px;
      border-radius: 10px;
      filter: brightness(1.1);
    }

    .left div {
      font-size: 28px;
      font-weight: 600;
      color: #f7b731;
      text-shadow: 2px 2px 10px rgba(0,0,0,0.7);
    }

    /* Navbar */
    .navbar {
      display: flex;
      list-style: none;
      gap: 30px;
      background: rgba(255, 255, 255, 0.1);
      padding: 10px 25px;
      border-radius: 50px;
      backdrop-filter: blur(5px);
    }

    .navbar li a {
      text-decoration: none;
      color: white;
      font-size: 18px;
      font-weight: 500;
      transition: 0.3s ease;
    }

    .navbar li a:hover {
      color: #f7b731;
      text-shadow: 0 0 10px #f7b731;
    }

    /* Buttons */
    .btn {
      background: #f7b731;
      color: black;
      border: none;
      padding: 10px 20px;
      border-radius: 25px;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
      transition: 0.3s ease;
    }

    .btn:hover {
      background: #ffd36b;
      transform: scale(1.05);
    }

    /* Container Section */
    .container {
      width: 40%;
      background: rgba(255, 255, 255, 0.1);
      backdrop-filter: blur(8px);
      margin: 100px auto;
      border-radius: 20px;
      padding: 40px;
      text-align: center;
      box-shadow: 0 0 20px rgba(255, 255, 255, 0.1);
      transition: 0.3s;
    }

    .container:hover {
      box-shadow: 0 0 25px rgba(247, 183, 49, 0.5);
    }

    .container h1 {
      font-size: 26px;
      color: #f7b731;
      margin-bottom: 25px;
    }

    .form-group input {
      width: 80%;
      margin: 10px 0;
      padding: 12px;
      font-size: 16px;
      border: none;
      border-radius: 10px;
      outline: none;
      text-align: center;
    }

    .form-group input:focus {
      border: 2px solid #f7b731;
      box-shadow: 0 0 10px #f7b731;
    }

    /* Girl Image */
    .girl-image {
      position: absolute;
      right: 60px;
      bottom: 60px;
    }

    .girl-image img {
      width: 280px;
      border-radius: 20px;
      transition: 0.3s ease;
    }

    .girl-image img:hover {
      transform: scale(1.05);
      box-shadow: 0 0 20px rgba(247, 183, 49, 0.6);
    }

    @media screen and (max-width: 900px) {
      header {
        flex-direction: column;
        gap: 20px;
      }

      .container {
        width: 85%;
      }

      .girl-image {
        display: none;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="left">
      <img src="logo.jpg" alt="Logo">
      <div>Honey's Gym</div>
    </div>

    <ul class="navbar">
      <li><a href="#">Home</a></li>
      <li><a href="#">About</a></li>
      <li><a href="#">Calculator</a></li>
      <li><a href="#">Contact</a></li>
    </ul>

    <div>
      <button class="btn">Call Now</button>
      <button class="btn">Email Us</button>
    </div>
  </header>

  <div class="container">
    <h1>Join the Best Gym in Bangalore 💪</h1>
    <form>
      <div class="form-group">
        <input type="text" placeholder="Enter your Name">
      </div>
      <div class="form-group">
        <input type="text" placeholder="Enter your Age">
      </div>
      <div class="form-group">
        <input type="text" placeholder="Enter your Gender">
      </div>
      <div class="form-group">
        <input type="text" placeholder="Enter your Locality">
      </div>
      <div class="form-group">
        <input type="email" placeholder="Enter your Email ID">
      </div>
      <div class="form-group">
        <input type="text" placeholder="Enter your Phone Number">
      </div>
      <button class="btn">Submit</button>
    </form>
  </div>

  <div class="girl-image">
    <img src="girlk.jpg" alt="Fitness Girl">
  </div>
</body>
</html>
