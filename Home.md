Welcome to the Gretax wiki!
🏋️‍♂️ Gretax
Gretax Readme
🏋️‍♂️ Gretax — Página Principal
💬 Bienvenido a Gretax

Somos Gretax, un gimnasio comprometido con ayudarte a alcanzar tus metas.
Ya sea que busques bajar de peso, mantener una dieta equilibrada, o llevar tu cuerpo a su máximo potencial, estamos aquí para acompañarte en cada paso. 💪

💻 Sobre el Proyecto

Este sitio fue desarrollado con React, una de las tecnologías más modernas para construir aplicaciones web rápidas y atractivas.
Su objetivo es mostrar los valores del entrenamiento, la motivación y la vida saludable de una forma moderna, simple y visual.

En Gretax creemos que cada persona puede superar sus límites con disciplina, constancia y apoyo.

El sitio está diseñado para ser responsive, adaptándose a cualquier dispositivo — desde una computadora de escritorio hasta un teléfono móvil.

⚙️ Tecnologías utilizadas

⚛️ React

⚡ Vite

🎨 TailwindCSS

🧠 JavaScript

🌟 Objetivo del sitio

Gretax busca inspirar a cada persona a dar su mejor versión a través del movimiento, la alimentación y la motivación.
Además, sirve como una plataforma informativa y visual para mostrar los servicios del gimnasio, planes y entrenadores.

📸 Galería de imágenes
![Captura de pantalla_4-10-2025_1218_f claro com ar](https://github.com/user-attachments/assets/d17a30ea-ea9f-4513-bfd3-bfd5339070ee)



<img width="1536" height="1024" alt="ChatGPT Image 6 oct 2025, 18_03_44" src="https://github.com/user-attachments/assets/866b8d0f-7bee-458e-aa53-ec50c489fe24" />

<img width="1536" height="1024" alt="ChatGPT Image 6 oct 2025, 18_09_55" src="https://github.com/user-attachments/assets/221a7f22-4dcb-4719-830e-7698dd45b959" />

👤 Autor

Desarrollado por Licor1998
💬 Sígueme para más proyectos y actualizaciones.

✨ Gracias por visitar Gretax. Tu esfuerzo, nuestro compromiso. 💪
⚛️ React Gretax es una página web desarrollada en React para representar la imagen de un gimnasio moderno y profesional.
Su objetivo es mostrar los valores del entrenamiento, la motivación y la vida saludable.

En Gretax, creemos que cada persona puede superar sus límites con disciplina, constancia y apoyo.
El sitio está diseñado para ser rápido, atractivo y responsive, ofreciendo una experiencia fluida tanto en escritorio como en móviles. Horarios de 9 am a 22 hs. Plan 1= 50.000 mil (Acceso a instalaciones: Uso libre de la sala de zona de cardio, y espacios para clases grupales, tipo de rutina. Acceso de musculación máximo 1 vez por semana free)

,$ Plan 2= 75.000 mil $  (Acceso a instalaciones: Uso libre de la sala de musculación, zona de cardio, y espacios para clases grupales) Plan 3= 100.000 mil $ rutina + entrenadores cualificados;(Acceso a instalaciones: Uso libre de la sala de musculación, zona de cardio, y espacios para clases grupales todo libre). Contacto: Luciano Calza, email:lucho.calza@hotmail.com tel:3435094091 import React from "react";

export default function Navbar() {
  return (
    <nav className="bg-white shadow-md fixed w-full z-30">
      <div className="max-w-6xl mx-auto px-4">
        <div className="flex justify-between items-center h-16">
          <a href="#hero" className="text-xl font-bold">Gretax</a>

          <div className="space-x-6">
            <a href="#servicios" className="hover:text-blue-600">Servicios</a>
            <a href="#entrenadores" className="hover:text-blue-600">Entrenadores</a>
            <a href="#galeria" className="hover:text-blue-600">Galería</a>
            <a href="#contacto" className="hover:text-blue-600">Contacto</a>
          </div>
        </div>
      </div>
    </nav>
  );
}html { scroll-behavior: smooth; }import Navbar from "./components/Navbar";
function App(){ return (<><Navbar /><Home/></>); }<section id="hero" className="relative h-[80vh]">
  <img src={hero} alt="Entrenamiento Gretax" className="w-full h-full object-cover" />
  <div className="absolute inset-0 bg-black/40 flex items-center">
    <div className="container mx-auto text-white px-4">
      <h1 className="text-4xl md:text-6xl font-bold">Transforma tu cuerpo con Gretax</h1>
      <p className="mt-4 max-w-xl">Planes personalizados, clases grupales y asesoramiento nutricional.</p>
      <a href="#contacto" className="inline-block mt-6 bg-yellow-400 text-black px-6 py-3 rounded">Empieza hoy</a>
    </div>
  </div>
</section><section id="servicios" className="py-12 bg-gray-50">
  <div className="container mx-auto px-4">
    <h2 className="text-2xl font-semibold mb-6">Servicios</h2>
    <div className="grid md:grid-cols-3 gap-6">
      <div className="p-6 bg-white rounded shadow">Entrenamiento personalizado</div>
      <div className="p-6 bg-white rounded shadow">Clases grupales</div>
      <div className="p-6 bg-white rounded shadow">Planes nutricionales</div>
    </div>
  </div>
</section>import React from "react";

export default function TrainerCard({ name, role, img, height }) {
  return (
    <div className="bg-white rounded shadow p-4">
      <img src={img} alt={`${name}`} className="w-full h-48 object-cover rounded" />
      <h3 className="mt-3 font-semibold">{name}</h3>
      <p className="text-sm text-gray-500">{role}</p>
      {height && <p className="text-sm mt-1">Altura aprox. {height} m</p>}
    </div>
  );
}import TrainerCard from "../components/TrainerCard";
import chico from "../assets/chico.jpg"; // tu imagen
import chica from "../assets/chica.jpg";

const trainers = [
  { name: "Lucas", role: "Entrenador", img: chico, height: 1.82 },
  { name: "María", role: "Coach", img: chica, height: 1.67 },
];

<section id="entrenadores" className="py-12">
  <div className="container mx-auto px-4">
    <h2 className="text-2xl font-semibold mb-6">Entrenadores</h2>
    <div className="grid md:grid-cols-2 gap-6">
      {trainers.map((t) => <TrainerCard key={t.name} {...t} />)}
    </div>
  </div>
</section>
export default function Gallery({ images }) {
  return (
    <section id="galeria" className="py-12 bg-gray-50">
      <div className="container mx-auto px-4">
        <h2 className="text-2xl font-semibold mb-6">Galería</h2>
        <div className="grid sm:grid-cols-2 md:grid-cols-3 gap-4">
          {images.map((src, i) => (
            <img key={i} src={src} alt={`Galería ${i+1}`} className="w-full h-48 object-cover rounded" loading="lazy" />
          ))}
        </div>
      </div>
    </section>
  );
} export default function Footer(){
  return (
    <footer className="bg-gray-900 text-gray-200 py-6 mt-12">
      <div className="container mx-auto px-4 text-center">
        © {new Date().getFullYear()} Gretax · Desarrollado por Licor1998
      </div>
    </footer>
  );
}Home
