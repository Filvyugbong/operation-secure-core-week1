OPERATION: SECURE CORE — THE BROKEN CONTAINER

Name: Filvy Ugbong
GitHub Username: Filvyugbong
Track: Laptop Track
Date: 3 December 2026

Part A — Prepare and Run the Stack

I used Kali Linux and Docker Compose to start and examine the Medusa application stack.

Commands used:

whoami && date
docker --version
docker compose version
git --version
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs medusa
curl -i http://localhost:9000/health
sudo docker compose down -v

Service roles

- Medusa: The main e-commerce backend. It manages store operations, products, customers and orders.
- PostgreSQL: Stores application data such as products, customers and orders.
- Redis: Supports caching and message handling.

Security risks

- Exposed service ports may allow unwanted access from other devices.
- Weak or default passwords can make unauthorized access easier.

The original healthy stack returned HTTP 200 OK from the health endpoint.

Part B — Diagnose and Repair the Broken Compose File

I examined the broken Compose file and used Docker Compose validation and container logs to identify configuration problems.

Problems identified and fixes

1. Invalid heading: The assignment heading was not valid YAML. I commented it out.
2. Undefined volume: "postgres_data" was used but not declared. I added the top-level volume declaration.
3. Database password mismatch: The password in "DATABASE_URL" did not match "POSTGRES_PASSWORD". I corrected the connection URL.
4. YAML formatting: A line break and indentation issue affected the database URL. I corrected the formatting.
5. Wrong backend port mapping: The backend was mapped to port 9001 inside the container, while Medusa listens on port 9000. I corrected it to "9000:9000".

I checked the corrected configuration and started the services. The Medusa logs reported that the server was ready on port 9000. My later host health check returned a connection reset, so I did not treat that test as a successful health check for Part B.

Part C — Create My Own Break

My deliberate break

I changed the PostgreSQL dependency name from:

"postgres:"

to:

"postgress:"

My prediction

I predicted that Docker Compose would report that "postgress" was an undefined service because the actual service name is "postgres".

Actual result

Docker Compose returned:

"service "medusa" depends on undefined service "postgress": invalid compose project"

My prediction was correct.

My fix and verification

I copied the broken file into "docker-compose.myfix.yml" and corrected "postgress" back to "postgres".

The repaired stack started successfully. PostgreSQL reported healthy, and the health endpoint returned:

"HTTP/1.1 200 OK"

"OK"

I then stopped and removed the containers and volumes.

AI Co-Pilot Prompt Journal

Prompt I asked:

“Why is Medusa failing to connect to PostgreSQL when the logs show "password authentication failed for user "postgres""?”

What the AI suggested:

The database password in the Medusa "DATABASE_URL" did not match the PostgreSQL password configured in the Compose file.

How I checked it:

I examined the Medusa and PostgreSQL logs. They showed an authentication failure. I corrected the password in the connection URL and restarted the containers.

What I learned:

AI suggestions are useful, but I must compare them with actual logs and test the result instead of accepting every suggestion without checking.

Reflection

This assignment helped me understand Docker Compose better and gave me practical experience working with containers. At first, I found the errors confusing, especially when the services failed to start. I learned that even a small mistake in a YAML file, such as indentation, a missing volume declaration or an incorrect service name, can prevent a whole application stack from running.

I also learned the importance of reading error messages and container logs carefully. In Part B, I corrected several configuration problems, including a database password mismatch and an incorrect port mapping. In Part C, I deliberately changed the PostgreSQL service name and predicted the error before testing it. The result matched my prediction. After correcting the name, the containers started, PostgreSQL became healthy, and the health endpoint returned HTTP 200 OK.

The experience taught me to be patient, troubleshoot step by step, and verify every fix. I now have a better understanding of how Medusa, PostgreSQL and Redis work together, and why correct configuration and basic security practices matter.

Evidence

Screenshots for this assignment are stored in the "screenshots/" folder. They should show the commands, errors, fixes and successful verification captured during the practical work.


