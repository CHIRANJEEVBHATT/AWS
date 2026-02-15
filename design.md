
# CivicAction Hub – System Design & Architecture
AI For Bharat Hackathon | Team Strivers

---

## 1. Architectural Philosophy

The system is designed as:

- AI-Orchestrated
- Event-Driven
- Cloud-Native
- Horizontally Scalable
- Stateless & Modular

The AI layer is not an add-on — it is the core decision engine.

---

## 2. Macro Architecture

User (WhatsApp)
→ WhatsApp Business API
→ AWS API Gateway
→ Backend Service (Node.js)
→ AI Processing Layer
→ Database + Object Storage
→ Dashboard & Notifications

---

## 3. Layered Architecture

### 3.1 Interaction Layer

- WhatsApp conversational bot
- Message parser
- Media handler (image/audio)

---

### 3.2 API & Backend Layer

- Express.js REST services
- Input validation middleware
- Authentication middleware
- Rate limiter
- Logging service

Core Services:

- Issue Service
- Case Clustering Service
- Escalation Service
- Evidence Service
- Analytics Service

---

### 3.3 AI Processing Pipeline

Step 1: Speech-to-Text
Step 2: Language Detection
Step 3: NLP Classification
Step 4: Entity Extraction
Step 5: Embedding Generation
Step 6: Similarity Matching
Step 7: Case Merge Decision
Step 8: LLM Content Generation

---

### 3.4 Similarity Engine Design

- Convert issue text into vector embeddings.
- Store embeddings in database.
- Use cosine similarity threshold.
- Combine semantic similarity + geographic proximity.
- If similarity > threshold → merge into case.

---

### 3.5 Data Architecture

MongoDB Collections:

Users
Issues
Cases
Evidence
Escalations
ActivityLogs

Embeddings stored alongside issues for fast lookup.

---

### 3.6 Storage Layer

- Amazon S3 for media files.
- Pre-signed URLs for secure uploads.
- Metadata stored in MongoDB.
- Access control policies enforced.

---

### 3.7 LLM Integration (AWS Bedrock)

Use cases:

- Petition drafting.
- Authority letter formatting.
- Social media escalation.
- Summary generation.

Prompt engineering ensures:

- Formal tone.
- Context retention.
- Region-specific details.
- No hallucinated authority names.

---

## 4. Scalability Design

- Stateless API services.
- Serverless deployment model.
- Horizontal scaling.
- Embedding caching.
- Indexed similarity search.

---

## 5. Security Model

- JWT-based authentication.
- Encrypted API gateway.
- Role-based dashboard access.
- Input sanitization.
- Rate limiting.

---

## 6. Observability & Monitoring

- API logging.
- Error tracking.
- Performance monitoring.
- Case resolution analytics.

---

## 7. Why This Architecture Wins

- AI deeply integrated.
- Real-time clustering.
- Bharat-scale multilingual access.
- Transparent civic lifecycle.
- Production-ready cloud deployment.