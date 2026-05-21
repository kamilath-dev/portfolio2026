<template>
  <div class="container mx-auto p-8 bg-gray-50 dark:bg-gray-900 min-h-screen">
    <header class="text-center mb-12">
      <h1 class="text-5xl font-extrabold text-gray-900 dark:text-white leading-tight">Kamilath OSSENI - Portfolio Développeur Front-end</h1>
      <p class="text-xl text-gray-600 dark:text-gray-300 mt-4">Passionnée par la création d'expériences utilisateur fluides et performantes.</p>
      <div class="mt-6 flex justify-center space-x-4">
        <a href="https://www.linkedin.com/in/kamilath-osseni/" target="_blank" class="flex items-center gap-2 text-blue-600 hover:text-blue-800 dark:text-blue-400 dark:hover:text-blue-200 transition duration-300 ease-in-out">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/></svg>
          LinkedIn
        </a>
        <a href="https://gitlab.com/kamilathosseni4" target="_blank" class="flex items-center gap-2 text-orange-600 hover:text-orange-800 dark:text-orange-400 dark:hover:text-orange-200 transition duration-300 ease-in-out">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M23.955 13.587l-1.342-4.135-2.664-8.189c-.135-.417-.724-.417-.859 0l-2.664 8.189H7.574l-2.664-8.189c-.135-.417-.724-.417-.859 0L1.387 9.452.045 13.587c-.121.374.02.786.34 1.021l11.615 8.439 11.615-8.439c.319-.235.461-.647.34-1.021"/></svg>
          GitLab
        </a>
        <a href="mailto:votre.email@example.com" class="flex items-center gap-2 text-green-600 hover:text-green-800 dark:text-green-400 dark:hover:text-green-200 transition duration-300 ease-in-out">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
          Contactez-moi
        </a>
      </div>
    </header>

    <section class="mb-16">
      <h2 class="text-4xl font-bold text-gray-800 dark:text-white mb-8 border-b-4 border-blue-500 pb-3">Projets Phares</h2>
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-10">
        <!-- Fiche Projet: TaskFlow -->
        <div class="bg-white dark:bg-gray-800 shadow-xl rounded-xl p-8 transform">
          <h3 class="text-3xl font-extrabold text-gray-900 dark:text-white mb-4">🚀 TaskFlow - SaaS de Gestion de Tâches Collaboratif</h3>
          <p class="text-gray-700 dark:text-gray-400 mb-6 leading-relaxed">
            Plateforme moderne de gestion de projets utilisant la méthode Kanban. Conçue pour la collaboration en temps réel,
            l'application permet de synchroniser les efforts d'une équipe avec une expérience utilisateur fluide et une approche "offline-first".
          </p>
          
          <div class="mb-5">
            <h4 class="text-xl font-semibold text-gray-800 dark:text-gray-200 mb-2">Problème Résolu :</h4>
            <p class="text-gray-700 dark:text-gray-400">
              Les équipes rencontrent souvent des difficultés à collaborer efficacement sur des tâches, nécessitant une synchronisation instantanée
              et un accès fiable même en l'absence de connexion internet.
            </p>
          </div>
          <div class="mb-5">
            <h4 class="text-xl font-semibold text-gray-800 dark:text-gray-200 mb-2">Solution Apportée :</h4>
            <p class="text-gray-700 dark:text-gray-400">
              Une application Kanban intuitive avec synchronisation en temps réel via WebSockets, un support PWA robuste pour le mode hors ligne,
              et une API sécurisée et performante développée avec Spring Boot.
            </p>
          </div>
          <div class="mb-5">
            <h4 class="text-xl font-semibold text-gray-800 dark:text-gray-200 mb-2">Stack Technique :</h4>
            <ul class="list-disc list-inside text-gray-700 dark:text-gray-400 space-y-1">
              <li>**Frontend** : Nuxt 3 (Vue.js 3), Tailwind CSS, WebSockets, PWA (Service Workers)</li>
              <li>**Backend** : Java 17 / Spring Boot 3, Spring Security + JWT, PostgreSQL, Docker</li>
            </ul>
          </div>
          <div class="mb-6">
            <h4 class="text-xl font-semibold text-gray-800 dark:text-gray-200 mb-2">Compétences Démontrées :</h4>
            <ul class="list-disc list-inside text-gray-700 dark:text-gray-400 space-y-1">
              <li>**Architecture & Clean Code** : Conception d'une architecture modulaire et maintenable. Voir <a href="https://gitlab.com/kamilathosseni4/auth-system/-/blob/main/docs/ARCHITECTURE.md" target="_blank" class="text-blue-500 hover:underline">ARCHITECTURE.md</a></li>
              <li>**DevOps / CI-CD** : Mise en place d'un pipeline GitLab CI/CD pour l'intégration et le déploiement continus. <a href="https://gitlab.com/kamilathosseni4/auth-system/-/pipelines" target="_blank" class="text-blue-500 hover:underline">Voir les Pipelines</a></li>
              <li>**Développement Temps Réel** : Implémentation de la synchronisation des tâches via WebSockets pour une expérience utilisateur dynamique.</li>
              <li>**Sécurité API** : Gestion de l'authentification et de l'autorisation via JWT avec Spring Security.</li>
              <li>**Conteneurisation & Déploiement** : Utilisation de Docker pour la conteneurisation et déploiement sur Render.</li>
            </ul>
          </div>
          <div class="flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-4 mt-6">
            <a href="https://auth-frontend-latest.onrender.com" target="_blank" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-6 rounded-lg text-lg text-center transition duration-300 ease-in-out">
              Voir la Démo Live
            </a>
            <a href="https://gitlab.com/kamilathosseni4/auth-system" target="_blank" class="bg-gray-600 hover:bg-gray-700 text-white font-bold py-3 px-6 rounded-lg text-lg text-center transition duration-300 ease-in-out">
              Code Source (GitLab)
            </a>
          </div>
        </div>

        <!-- Zone pour la Vidéo (à côté de la fiche projet) -->
        <div class="bg-white dark:bg-gray-800 shadow-xl rounded-xl p-8 overflow-hidden border border-gray-200 dark:border-gray-700 shadow-inner bg-gray-100 dark:bg-gray-700 self-start">
          <video 
            autoplay 
            loop 
            muted 
            playsinline 
            controls
            class="w-full h-auto rounded-lg">
            <source src="/video/taskflow-demo.mp4" type="video/mp4">
            Votre navigateur ne supporte pas la lecture de vidéos.
          </video>
          <p class="text-center text-gray-600 dark:text-gray-400 mt-4 text-sm">Démo de l'application TaskFlow en action.</p>
        </div>
        <!-- Vous pouvez ajouter d'autres fiches projets ici -->
      </div>
    </section>

    <section class="mb-16">
      <h2 class="text-4xl font-bold text-gray-800 dark:text-white mb-8 border-b-4 border-blue-500 pb-3">Compétences Clés</h2>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div class="bg-white dark:bg-gray-800 shadow-xl rounded-xl p-6">
          <h3 class="text-2xl font-bold text-gray-900 dark:text-white mb-3">Développement Front-end</h3>
          <ul class="list-disc list-inside text-gray-700 dark:text-gray-400 space-y-1">
            <li>Vue.js, Nuxt 3</li>
            <li>JavaScript/TypeScript</li>
            <li>HTML5, CSS3, Tailwind CSS</li>
            <li>PWA (Progressive Web Apps)</li>
            <li>Accessibilité & Responsive Design</li>
          </ul>
        </div>
        <div class="bg-white dark:bg-gray-800 shadow-xl rounded-xl p-6">
          <h3 class="text-2xl font-bold text-gray-900 dark:text-white mb-3">Développement Back-end</h3>
          <ul class="list-disc list-inside text-gray-700 dark:text-gray-400 space-y-1">
            <li>Java, Spring Boot 3</li>
            <li>API RESTful</li>
            <li>Bases de données (PostgreSQL)</li>
            <li>Authentification JWT</li>
          </ul>
        </div>
        <div class="bg-white dark:bg-gray-800 shadow-xl rounded-xl p-6">
          <h3 class="text-2xl font-bold text-gray-900 dark:text-white mb-3">DevOps & Outils</h3>
          <ul class="list-disc list-inside text-gray-700 dark:text-gray-400 space-y-1">
            <li>Git, GitLab CI/CD</li>
            <li>Docker, Conteneurisation</li>
            <li>Gestion de projet (Kanban, Agile)</li>
            <li>Documentation technique (Mermaid, ADR)</li>
          </ul>
        </div>
      </div>
    </section>

    <footer class="text-center text-gray-600 dark:text-gray-400 mt-16 text-sm">
      <p>&copy; 2026 Kamilath OSSENI. Tous droits réservés. Dernière mise à jour : Mai 2026.</p>
      <p>Conçu avec Nuxt 3 et Tailwind CSS.</p>
    </footer>
  </div>
</template>

<script setup>
// Vous pouvez ajouter des scripts Vue ici si nécessaire, par exemple pour des animations ou des données dynamiques.
// Pour ce portfolio statique, ce n'est pas strictement nécessaire.
// Assurez-vous d'avoir une police comme 'Inter' importée globalement si vous la spécifiez dans le CSS.
</script>

<style>
/* Vous pouvez ajouter des styles globaux ici ou utiliser Tailwind CSS */
body {
  font-family: 'Inter', sans-serif; /* Exemple: Assurez-vous d'importer cette police via Google Fonts ou autre */
}
</style>