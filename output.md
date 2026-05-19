
//Question 10
//1
{
  "data": {
    "tasks": [
      {
        "completed": false,
        "description": "Créer une interface utilisateur réactive en utilisant React et Redux pour un site e-commerce.",
        "id": "1",
        "title": "Développement Front-end pour Site E-commerce"
      },
      {
        "completed": false,
        "description": "Implémenter un système d'authentification et d'autorisation pour une application web en utilisant Node.js, Express et Passport.js.",
        "id": "2",
        "title": "Développement Back-end pour Authentification Utilisateur"
      },
      {
        "completed": false,
        "description": "Développer et exécuter des plans de test et des cas de test complets.",
        "id": "3",
        "title": "Tests et Assurance Qualité pour Application Web"
      }
    ]
  }
}
//2
mutation Mutation{
  addTask(
    title: "learn GraphQL"
    description: "description"
    completed: true
  ) {
    id
    title
    description
    completed
  }
}
