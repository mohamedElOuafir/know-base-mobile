# Know Base Mobile

An Android client project connected to backend services, including a Spring Boot application and a Python retrieval-augmented generation (RAG) service. The architecture brings a mobile interface together with API and language-processing components.

## Components

- **Android app:** native Android project using Gradle, AndroidX, Material components, Retrofit, and Glide.
- **Service backend:** Spring Boot application with web, security, JPA, and PostgreSQL dependencies.
- **RAG service:** Python service built around FastAPI and LangChain-related libraries, with document and embedding tooling.

## Repository structure

```text
.
├── frontend/                 # Android application
│   ├── app/
│   ├── build.gradle.kts
│   └── gradlew
└── backend/
    ├── service-backend/      # Spring Boot API
    └── RAG-service/          # Python RAG service
```

## Development

### Android client

Open `frontend/` in Android Studio and let Gradle sync the project. The app module uses the Android Gradle plugin and targets the Android SDK configured in its Gradle files. Configure the API base URL for your development environment before connecting the app to a backend.

### Spring Boot service

The backend Maven project is in `backend/service-backend/`. It requires a compatible JDK and Maven; a Maven wrapper is included. Review the application configuration and set the PostgreSQL connection and authentication settings for your environment.

### RAG service

The Python service and its dependency list are in `backend/RAG-service/`. Configure any model-provider credentials and service endpoints through environment variables before launching it. Do not commit API keys or database credentials.

## Deployment

Dockerfiles and a backend Compose file are included as starting points. Review their environment configuration and networking before deploying; production secrets and service URLs must be supplied securely.

## License

No license is currently specified in this repository.
