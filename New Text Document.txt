import streamlit as st
import time
import re

# --- 1. PREP: Load all "Knowledge Base" (RAG) content ---
# This is "pre-baked." We load our two different runbooks into memory.

@st.cache_data
def load_knowledge_base():
    # Load IT Runbook
    try:
        with open("runbook_it_fix.md", "r") as f:
            it_runbook = f.read()
    except FileNotFoundError:
        it_runbook = "## ERROR: `runbook_it_fix.md` not found."

    # Load Business Runbook
    try:
        with open("runbook_business_fix.md", "r") as f:
            business_runbook = f.read()
    except FileNotFoundError:
        business_runbook = "## ERROR: `runbook_business_fix.md` not found."
        
    return {
        "it": it_runbook,
        "business": business_runbook
    }

# --- 2. PREP: Load all Log Scenarios ---
@st.cache_data
def load_log_files():
    scenarios = {}
    
    # IT Scenarios
    try:
        with open("it_logs_healthy.txt", "r") as f:
            scenarios["it_healthy"] = f.readlines()
    except FileNotFoundError:
        scenarios["it_healthy"] = ["ERROR: `it_logs_healthy.txt` not found.\n"]

    try:
        with open("it_logs_failing.txt", "r") as f:
            scenarios["it_failing"] = f.readlines()
    except FileNotFoundError:
        scenarios["it_failing"] = ["ERROR: `it_logs_failing.txt` not found.\n", "[WARN] File missing.\n", "[WARN] File missing.\n"]

    # Business Scenarios
    try:
        with open("biz_logs_healthy.txt", "r") as f:
            scenarios["biz_healthy"] = f.readlines()
    except FileNotFoundError:
        scenarios["biz_healthy"] = ["ERROR: `biz_logs_healthy.txt` not found.\n"]
        
    try:
        with open("biz_logs_at_risk.txt", "r") as f:
            scenarios["biz_at_risk"] = f.readlines()
    except FileNotFoundError:
        scenarios["biz_at_risk"] = ["ERROR: `biz_logs_at_risk.txt` not found.\n", "[WARN] File missing.\n", "[WARN] File missing.\n"]
        
    return scenarios

# Load all our assets
KNOWLEDGE_BASE = load_knowledge_base()
LOG_SCENARIOS = load_log_files()

# --- 3. The Streamlit Dashboard ---
st.set_page_config(layout="wide")
st.title("🛡️ Live Predictive Agent Factory Demo")

# --- 4. Scenario Selection ---
# This is the "factory" part - we select which "product" to demo
st.sidebar.header("Agent Factory Controls")
demo_scenario = st.sidebar.radio(
    "1. Select Demo Scenario:",
    ('IT: Incident Prediction (AMS UC 3)', 'Business: Delinquency Prediction (Utilities UC 6)'),
    key="scenario_choice"
)

# Set the log file and runbook based on the scenario
if "IT:" in demo_scenario:
    scenario_key = "it"
    healthy_log_key = "it_healthy"
    fail_log_key = "it_failing"
    runbook_key = "it"
    st.sidebar.info("This demo shows the agent predicting an IT failure and triggering a self-healing runbook.")
else:
    scenario_key = "business"
    healthy_log_key = "biz_healthy"
    fail_log_key = "biz_at_risk"
    runbook_key = "business"
    st.sidebar.info("This demo shows the *same agent* predicting customer delinquency and suggesting a business action.")

# Radio button to select which log file to stream
log_source_key = st.sidebar.radio(
    "2. Select Data Source:", 
    ('Healthy Data Stream', 'At-Risk Data Stream'),
    key="log_source_choice"
)

# Map selection to the correct log data
log_data_to_stream = LOG_SCENARIOS[healthy_log_key] if "Healthy" in log_source_key else LOG_SCENARIOS[fail_log_key]


# --- 5. The Live Dashboard UI ---
col1, col2 = st.columns(2)

col1.header("📡 Live Data Stream")
log_placeholder = col1.empty() # A box to "stream" logs into

col2.header("🔮 Agent Analysis & Action")
status_placeholder = col2.empty() # A box for the "Alert"
runbook_placeholder = col2.empty() # A box for the "Runbook"


# --- 6. The "Live" Log Processing Loop ---
if st.sidebar.button("Start Stream", type="primary"):
    
    status_placeholder.info("Monitoring... System status is **HEALTHY**.")
    runbook_placeholder.empty()
    log_stream_content = ""
    pattern_count = 0

    for line in log_data_to_stream:
        
        log_stream_content = line + log_stream_content
        log_placeholder.code(log_stream_content)

        # --- This is the "BRAIN" (Simplified) ---
        
        # Simple Rule 1: Predictive Pattern
        if "WARN" in line:
            pattern_count += 1
            
            if pattern_count >= 2:
                st.toast(f"📈 Predictive Pattern Detected!", icon="⚠️")
                status_placeholder.warning(f"**PREDICTIVE ALERT: Failure is Likely**\n\n**Pattern:** Multiple `WARN` events detected (`{pattern_count}` events). This pattern often precedes a critical failure.")
                
                # Trigger the "Knowledge" base
                if pattern_count == 2: # Only show this once
                    with st.spinner("Agent is finding a solution..."):
                        runbook_placeholder.markdown(KNOWLEDGE_BASE[runbook_key])

        # Simple Rule 2: Critical Event
        elif "ERROR" in line or "CRITICAL" in line:
            st.toast(f"🚨 Critical Event Detected!", icon="🔥")
            status_placeholder.error(f"**CRITICAL EVENT: FAILURE IMMINENT!**\n\n**Trigger:** `{line.strip()}`")
            
            # Trigger the "Knowledge" base
            if pattern_count < 2: # If it hasn't already been shown
                 with st.spinner("Agent is finding a solution..."):
                    runbook_placeholder.markdown(KNOWLEDGE_BASE[runbook_key])

        # Slow down the demo so people can read
        time.sleep(1.0)

    st.sidebar.success("Stream finished.")