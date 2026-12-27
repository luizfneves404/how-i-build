Below each choice of tech, a brief explanation of why.
Consider, IN ORDER, if each option satisfies your use case. This maximizes simplicity and minimizes price early-stage. Later options cover more use cases and offer more flexibility.

## **Docker**
FastAPI
- Python, if you need it: better access to ML, data science, etc.
- Very type safe, possible to use openapi.json to generate types for frontend, though unfortunately with codegen (Rule 3)

# Deployment

Best VPS provider = best performance/price
- Oracle Always Free Tier, if you have. Note: VERY HARD TO ACTUALLY GET THE INSTANCES in my experience. Many 500 errors blocking me from getting access, i gave up.
- Hetzner CX22 (€3.29/mo, 2 vCPU, 4 GB RAM) or CAX21 (ARM, more RAM per euro).

Docker deployment (use terraform (with modules))
- GCP cloud run
- Render
- Railway
- Best VPS + dokploy
