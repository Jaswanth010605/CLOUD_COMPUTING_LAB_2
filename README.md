# CLOUD_COMPUTING_LAB_2


This lab project focuses on exploring Monolithic Architecture through a practical, hands-on application called the "Great Indian Fest Combo". By building, breaking, and optimizing a single-unit application, the project demonstrates the inherent risks and performance characteristics of monoliths compared to microservices.





🏛️ Project Overview: The Monolith Concept
The application simulates a college fest management system where all core features—Registration, Event Listing, Checkout, and Dashboards—are handled by a single FastAPI application and a shared database.



Using the analogy of a "single counter" at a festival, the project illustrates that while monoliths are simple to develop and deploy, they suffer from a Single Point of Failure: if one small part (like the checkout logic) crashes, the entire system goes down.




🛠️ Key Activities & Technical Tasks
1. Observing System Failure
The lab intentionally includes a "division by zero" bug in the checkout module. Because the app is monolithic, visiting the /checkout endpoint triggers a system-wide crash, demonstrating how a single error can paralyze all other functional modules.




2. Performance & Load Testing
Using Locust, an open-source load-testing tool, the project measures how the monolithic server handles multiple concurrent users. We specifically monitored:



Average Response Time (ms) 


Requests Per Second (RPS) 

3. Code Optimization
The project involved identifying and fixing "bottlenecks"—inefficient code that slows down the system under load.


The Fix: We replaced an inefficient while loop (incrementing totals one by one) with an optimized for loop that aggregates values directly.



The Result: Post-optimization testing showed a measurable drop in average response time (e.g., from ~113 ms to ~107 ms), improving the application's efficiency without changing its underlying architecture.

🚀 Key Takeaways

Simplicity vs. Scalability: Monoliths are excellent for small teams and quick deployments but struggle when individual features need to scale independently.




Tight Coupling: All modules (UI, Logic, Database) exist in the same process, making communication fast but creating high inter-dependency.



Modern Tools: Even for monolithic builds, using modern frameworks like FastAPI allows for asynchronous programming and easy future migration to cloud-native environments.
