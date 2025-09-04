<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Foto Muncul dengan Efek</title>
  <style>
    body {
      background-color: #111;
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .photo-container {
      opacity: 0;
      transform: scale(0.2) rotate(0deg);
      animation: popIn 2s ease-out forwards;
    }

    .photo-container img {
      width: 250px;
      height: 250px;
      border-radius: 50%;
      object-fit: cover;
      border: 5px solid white;
      box-shadow: 0 0 30px rgba(255, 255, 255, 0.3);
    }

    @keyframes popIn {
      0% {
        opacity: 0;
        transform: scale(0.2) rotate(0deg);
      }
      100% {
        opacity: 1;
        transform: scale(1) rotate(720deg);
      }
    }
  </style>
</head>
<body>

  <div class="photo-container">
    <img src="foto.jpg" alt="Foto Efek">
  </div>

</body>
</html>
