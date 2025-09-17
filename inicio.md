<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Peluquería</title>
  <link rel="stylesheet" href="styles.css">

  <!-- Font Awesome para iconos -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
</head>
<body>
  <!-- Header -->
  <header>
    <div class="logo"><h1>Peluquería</h1></div>
    <nav>
      <ul>
        <li><a href="#">Inicio</a></li>
        <li><a href="#">Servicios</a></li>
        <li><a href="#">Nosotros</a></li>
        <li><a href="#">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <!-- Sidebar con iconos -->
  <aside class="sidebar">
    <h3>Síguenos</h3>
    <ul>
      <li><a href="#"><i class="fab fa-facebook"></i> Facebook</a></li>
      <li><a href="#"><i class="fab fa-instagram"></i> Instagram</a></li>
      <li><a href="#"><i class="fab fa-whatsapp"></i> WhatsApp</a></li>
    </ul>
  </aside>

  <!-- Main -->
  <main>
    <div class="carousel">
      <img src="img1.jpg" class="active" alt="Peluquería 1">
      <img src="img2.jpg" alt="Peluquería 2">
      <img src="img3.jpg" alt="Peluquería 3">
      <div class="prev">&#10094;</div>
      <div class="next">&#10095;</div>
    </div>
  </main>

  <div class="dots">
    <span class="active"></span>
    <span></span>
    <span></span>
  </div>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 Peluquería | Todos los derechos reservados</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
