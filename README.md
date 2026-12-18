<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Portfolio personal de George Florin Barbu, estudiante de desarrollo web.">
    <title>George Florin Barbu | Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Segoe UI', sans-serif;
            background: #0b0b12;
            color: #f1f1f1;
            line-height: 1.6;
        }

        header {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 20px 10%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(11, 11, 18, 0.9);
            backdrop-filter: blur(12px);
            z-index: 100;
            border-bottom: 1px solid #252535;
        }

        .logo {
            font-size: 1.3rem;
            font-weight: bold;
            color: #a78bfa;
        }

        nav a {
            color: #ccc;
            text-decoration: none;
            margin-left: 25px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #a78bfa;
        }

        section {
            padding: 100px 10%;
        }

        .hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 6vw, 4.5rem);
            margin: 15px 0;
        }

        .hero h1 span {
            color: #a78bfa;
        }

        .hero p {
            color: #aaa;
            font-size: 1.2rem;
            max-width: 650px;
        }

        .tag {
            color: #a78bfa;
            font-weight: bold;
            letter-spacing: 3px;
            text-transform: uppercase;
        }

        .button {
            display: inline-block;
            margin-top: 30px;
            padding: 12px 25px;
            border: 1px solid #a78bfa;
            border-radius: 8px;
            color: #a78bfa;
            text-decoration: none;
            transition: 0.3s;
        }

        .button:hover {
            background: #a78bfa;
            color: #0b0b12;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 35px;
        }

        h2 span {
            color: #a78bfa;
        }

        .about {
            background: #11111b;
        }

        .about p {
            color: #bbb;
            max-width: 800px;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
        }

        .card {
            padding: 25px;
            background: #151522;
            border: 1px solid #29293d;
            border-radius: 12px;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: #a78bfa;
        }

        .card h3 {
            color: #a78bfa;
            margin-bottom: 12px;
        }

        .card p {
            color: #aaa;
        }

        .skills {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        }

        .skill {
            padding: 10px 18px;
            background: #191927;
            border: 1px solid #35354c;
            border-radius: 8px;
            color: #c4b5fd;
        }

        .contact {
            background: #11111b;
            text-align: center;
        }

        .contact p {
            color: #aaa;
        }

        footer {
            text-align: center;
            padding: 25px;
            color: #666;
            border-top: 1px solid #252535;
        }

        @media (max-width: 650px) {
            header {
                padding: 15px 5%;
                flex-direction: column;
                gap: 10px;
            }

            nav a {
                margin: 0 8px;
                font-size: 0.85rem;
            }

            section {
                padding: 90px 7%;
            }
        }
    </style>
</head>

<body>

    <header>
        <div class="logo">George.dev</div>
        <nav>
            <a href="#home">Inicio</a>
            <a href="#about">Sobre mí</a>
            <a href="#education">Formación</a>
            <a href="#skills">Habilidades</a>
            <a href="#contact">Contacto</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <span class="tag">Estudiante de informática</span>
        <h1>Hola, soy <span>George Florin Barbu</span></h1>
        <p>
            Estudiante de Desarrollo de Aplicaciones Web (DAW),
            apasionado por la tecnología, la informática y el
            desarrollo de software.
        </p>
        <a href="#about" class="button">Conoce más sobre mí</a>
    </section>

    <section class="about" id="about">
        <h2>Sobre <span>mí</span></h2>
        <p>
            Soy George Florin Barbu, estudiante del ámbito de la
            informática. He completado el ciclo formativo de
            Sistemas Microinformáticos y Redes (SMX) y actualmente
            estoy cursando el primer año de Desarrollo de
            Aplicaciones Web (DAW).

            Me interesa seguir aprendiendo, mejorar mis habilidades
            técnicas y desarrollar proyectos que me permitan
            crecer tanto personal como profesionalmente.
        </p>
    </section>

    <section id="education">
        <h2>Mi <span>formación</span></h2>

        <div class="cards">
            <div class="card">
                <h3>SMX</h3>
                <p><strong>Sistemas Microinformáticos y Redes</strong></p>
                <p>
                    Formación en montaje y mantenimiento de equipos,
                    sistemas operativos, redes informáticas y soporte técnico.
                </p>
                <br>
                <span class="tag">Completado</span>
            </div>

            <div class="card">
                <h3>DAW</h3>
                <p><strong>Desarrollo de Aplicaciones Web</strong></p>
                <p>
                    Actualmente cursando el primer año, aprendiendo
                    programación, desarrollo web y tecnologías
                    relacionadas con aplicaciones.
                </p>
                <br>
                <span class="tag">En curso</span>
            </div>
        </div>
    </section>

    <section id="skills">
        <h2>Mis <span>habilidades</span></h2>

        <div class="skills">
            <span class="skill">Informática</span>
            <span class="skill">Hardware</span>
            <span class="skill">Sistemas operativos</span>
            <span class="skill">Redes</span>
            <span class="skill">HTML</span>
            <span class="skill">CSS</span>
            <span class="skill">Programación</span>
            <span class="skill">Desarrollo web</span>
        </div>
    </section>

    <section class="contact" id="contact">
        <h2>Contacto</h2>
        <p>¿Quieres contactar conmigo o conocer mis proyectos?</p>

        <!-- Sustituye TU_USUARIO por tu usuario de GitHub -->
        <a class="button"
           href="https://github.com/TU_USUARIO"
           target="_blank">
            Mi GitHub
        </a>
    </section>

    <footer>
        <p>© <span id="year"></span> George Florin Barbu. Todos los derechos reservados.</p>
    </footer>

    <script>
        document.getElementById("year").textContent =
            new Date().getFullYear();
    </script>

</body>
</html>
