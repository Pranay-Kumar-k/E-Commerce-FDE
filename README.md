# E-Commerce-FDE

## Run the application stack

The Docker Compose stack includes the Juice Shop frontend and API, the AI product
assistant, and ChromaDB for persistent product embeddings.

1. Add your OpenAI API key as `OPENAI_API_KEY` in `juice-shop/.env`. Keep this
   file local; it is excluded from Docker build contexts and Git.
2. From the repository root, start the services:

   ```powershell
   Set-Location .\juice-shop
   docker compose up --build -d
   docker compose ps
   ```

3. Open `http://localhost:3001` and use the Product assistant widget. The
   assistant API is also available at `http://localhost:8000/docs`; ChromaDB
   listens on `http://localhost:8001`.

The assistant waits for the application and ChromaDB to become healthy, then
indexes the product catalog on its first start. To view startup logs, run
`docker compose logs -f assistant`. See [the assistant guide](juice-shop/python-assistant/README.md)
for API usage and configuration options.

Add everything including AI assistant and vector DB to the Docker compose file and ensure all the containers are up and running most importantly frontend can interact with AI assistant