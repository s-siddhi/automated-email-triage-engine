### AUTOMATED EMAIL TRIAGE ENGINE
an enterprise ready automation workflow that processes , categorizes and drafts replies to incoming business emails using LLMs and process automation

### THE PROBLEM
in modern business , manually sorting through customer support , sales leads , and spam/junk emails is a massive time sink. this project replaces manual email triage with an autonomous system that ensures high-priority leads are addressed immediately while junk is filtered out.

### WORKFLOW (nodes used)
1. gmail trigger: listens for incoming mails in real time
2. AI classification : uses a LLM to analyze the email body and categorize it as sales , junk or enquiry
3. logic gate: a custom javascript based execution layer filters out junk and prevents the system from replying to irrelevant messages
4. Google sheets: automatically logs all email and ai analysis into a google sheet 
5. auto-response : uses gmail node (send a message) , drafts professional , context - aware replies for inquiries using dynamic placeholders

### KEY FEATURES 
* automates the workflow , saving hours of manual labor
* prevents automated responses to spam/junk
* built to be easily retrained or repurposed for different business domains

### TECH STACK
* AUTOMATION - n8n 
* NODES - gmail trigger , ai agent (openAI) , js code , google sheet (append row), gmail (send a message)

### how to deploy
1. download the workflow.json file and import it into your n8n instance 
2. connect your gmail and openAI/gemini credentials
3. update the system prompt in AI node to suit your specific business context
4. set the workflow to active or publish the workflow and monitor your google sheet for automated logs

