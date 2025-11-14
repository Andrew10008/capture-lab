# CAPTURE LAB: Complete Project Overview

## Executive Summary

**Capture Lab** is a sophisticated life configuration analysis system that helps people identify their structural captures and navigate toward adjacent possible life forms. Unlike traditional recommendation systems that optimize for "more of the same," Capture Lab is a **mobility optimizer** that maps where users are in the symbolic order and suggests realistic moves that respect their constraints while opening new possibilities.

**Core Innovation:** Using LLM semantic embeddings as a structural imaging tool to map symbolic capture topology, integrating both conscious narratives and unconscious drive circuits, then calculating adjacent reachable configurations in embedding space.

**Philosophical Foundation:** Process ontology + hermeneutics. Freedom isn't escape from structure—it's the capacity to shift between different structural captures when one becomes deadening.

---

## I. PHILOSOPHICAL & THEORETICAL FOUNDATION

### 1.1 Core Ontology

**Hermeneutics**
- Reality is interpretively accessed through situated understanding
- Meaning emerges from context and position in symbolic order
- No "view from nowhere"—all analysis is perspective-dependent

**Object Nature**
- Every form contains latent possibilities (could-be-otherwise)
- A truck driver isn't just a truck driver; the form contains: discipline, solitude-tolerance, logistics thinking, geographic knowledge, independence
- These capacities can be rehoused in different structural configurations
- Object nature = what this form contains in potential

**Pervasive Prehension (Winds)**
- All forms are moved by forces:
  - Internal drives: libidinal, aggressive, survival
  - External forces: economic, technological, cultural, biological, aging, climate
- Forms are temporary stabilizations in a field of forces
- Nothing is static; all configurations are processual

**Processual View**
- No fixed "true self" to discover
- Identity = flow through different configurations
- Freedom = mobility capacity, not final liberation
- Happiness = movement itself, not arrival at ideal state

### 1.2 Theory of Structural Capture

**Definition:** Capture = a form held narrowly/rigidly relative to its object nature

**Four Core Dimensions:**

1. **Form** (current configuration)
   - The role/identity/situation you currently occupy
   - Examples: "lonely divorced truck driver," "emotional caretaker in family," "corporate manager in dead-end role"

2. **Structural Capture** (how tightly held)
   - **Economic sanctions**: Can't leave without losing income/housing/security
   - **Social sanctions**: Family shame, community exile, status loss, relationship rupture
   - **Narrative sanctions**: "This is just who I am / how things are / what people like me do"
   - **Ideological dimension**: Often invisible, taken for granted, "outside language"
   - Most people cannot see their own capture because it's structured into their available symbolic resources

3. **The Real** (cracks/failures/breakdowns)
   - Where the form cannot contain what's happening
   - Symptoms: burnout, divorce, accidents, illness, quiet desperation, "this is not me" moments
   - Signals that current capture is running out or becoming unsustainable
   - NOT noise or deviation—these are data about structural failure

4. **Jouissance** (the hidden glow)
   - Where suffering = satisfaction at an unconscious level
   - Where drive circuit and narrative structure knot together
   - "I hate this but it proves I'm strong/caring/hardcore/chosen/real"
   - The secret psychic reward that keeps the capture in place
   - Must be identified and rerouted, not eliminated

**Critical Insight:**
People don't see their own capture because:
- It's encoded in their symbolic order (culture, language, available narratives)
- It's rewarding at an unconscious level (jouissance provides psychic charge)
- It's enforced by material constraints (economic, geographic, familial obligations)
- They lack metacognitive distance from their position

### 1.3 Jouissance Detection Methodology

**The Sophisticated Two-Layer Analysis:**

**Layer 1: Drive Level (Basic Circuits)**
- Start with fundamental drives: sexual, aggressive, survival
- What objects are being pursued?
- How is desire structured? (distance, impossibility, fantasy-objects, transactional clarity)
- What satisfactions are being sought and found?

**Example:** Lonely divorced truck driver → Thailand
- Drive level: Sexual drive seeking object-at-distance
- Configuration: Exotic, available, younger, transactional, geographically remote
- The circuit keeps desire alive through structural barriers (language, culture, economics)
- Satisfaction through pursuing something that can't fully satisfy (allowing pursuit to continue)

**Layer 2: Narrative Level (Organizing Stories)**
- What stories organize and justify the drive?
- What does this say about identity, worth, possibility?
- What cultural scripts are being enacted?

**Example continued:**
- "I'm a man who doesn't need domestic entanglement"
- "Real connection failed once (divorce), so I'm done with that game"
- "I'm seeking something authentic/raw/honest—not like Western women"
- "I deserve this after what I've been through"

**The Knot (Where Jouissance Lives):**
How narrative structures the drive to only seek satisfaction in forms that reproduce the capture:

The narrative about **masculine independence** STRUCTURES the drive to seek satisfaction only in forms that won't threaten isolation (transactional, foreign, temporary). Meanwhile, the **drive energizes the narrative**: loneliness isn't dead—it's charged with anticipation.

**The Jouissance Pattern:**
He gets to be:
- The independent man (narrative satisfaction)
- Who is pursuing sexual satisfaction (drive satisfaction)
- In a way that ensures he stays lonely (reproducing the condition)
- While feeling like he's escaping loneliness (conscious goal)
- And maintaining moral superiority over "needy" men and "demanding" Western women

**Detection Strategy for the Product:**

Prompts must work on BOTH levels:
1. "What are you literally wanting/fantasizing about?" (drive)
2. "What does this say about who you are / what you deserve / what's possible?" (narrative)
3. "How does the fantasy help you stay in the current situation?" (the knot)

User interface should ask:
- "What's secretly satisfying/energizing here, even if you also hate it?"
- Flag contradictory statements in user input
- Identify "proud suffering" patterns
- Flag "I know it's bad but..." constructions

LLM should be prompted to:
- Highlight contradictions between stated goals and chosen strategies
- Identify where suffering and pride/pleasure linguistically co-occur
- Detect when proposed "solutions" structurally reproduce the problem

---

## II. THE SYMBOLIC ATTACHMENT TOPOLOGY CALCULATOR

**Purpose:** Before any capture analysis, situate the user in their symbolic environment and calculate their structural binding across multiple dimensions.

**Core Insight:** Education level, cultural position, economic status, etc. aren't just demographics—they're **mobility indicators** within the symbolic order. Same topology at different positions means different things.

### 2.1 Attachment Factors Schema

```python
SYMBOLIC_ATTACHMENT_FACTORS = {
    # MOBILITY ENHANCERS (loosen attachment)
    
    "education_level": {
        "none": 0,
        "secondary": 1,
        "vocational": 1.5,
        "university": 3,
        "graduate": 4,
        "autodidact_extensive": 3.5
    },
    
    "linguistic_resources": {
        "monolingual": 0,
        "bilingual_functional": 2,
        "bilingual_native": 3,
        "multilingual": 4
    },
    
    "geographic_mobility": {
        "never_left_hometown": 0,
        "regional_moves": 1,
        "national_moves": 2,
        "international_lived": 4,
        "multiple_countries": 5
    },
    
    "class_trajectory": {
        "stable_same_class": 0,
        "downward_mobile": 1,      # creates distance but painful
        "upward_mobile": 3,         # exposes to multiple orders
        "cross_class_exposure": 2   # worked service + professional
    },
    
    "cultural_hybridity": {
        "monocultural": 0,
        "bicultural_family": 3,
        "multicultural_environment": 2,
        "cultural_code_switching": 4
    },
    
    "metacognitive_exposure": {
        "none": 0,
        "therapy_past": 2,
        "therapy_ongoing": 3,
        "meditation_serious": 2,
        "philosophy_engagement": 2,
        "psychoanalysis": 4
    },
    
    # CAPTURE INTENSIFIERS (tighten attachment)
    
    "religious_ideological_binding": {
        "secular_loose": 0,
        "cultural_religious": 1,
        "practicing_moderate": 2,
        "devout_community": 4,
        "fundamentalist": 5
    },
    
    "community_density": {
        "atomized_urban": 0,
        "loose_networks": 1,
        "tight_community": 3,
        "insular_community": 4,
        "total_institution": 5        # military, monastery, closed
    },
    
    "economic_precarity": {
        "secure_flexible": 0,
        "stable_but_dependent": 2,
        "paycheck_to_paycheck": 4,
        "survival_mode": 5
    },
    
    "family_obligations": {
        "independent": 0,
        "some_obligations": 2,
        "primary_caretaker": 4,
        "extended_family_node": 5
    }
}
```

### 2.2 Topology Calculation Algorithm

```python
def calculate_symbolic_attachment_topology(user_factors):
    """
    Returns topology map showing:
    - Overall mobility score (0-100)
    - Tight attachment points (what's holding them)
    - Loose attachment points (where they have space)
    - Metacognitive capacity (can they see their capture?)
    """
    
    # Calculate mobility (enhancers)
    mobility = (
        user_factors["education_level"] +
        user_factors["linguistic_resources"] +
        user_factors["geographic_mobility"] +
        user_factors["class_trajectory"] +
        user_factors["cultural_hybridity"] +
        user_factors["metacognitive_exposure"]
    )
    
    # Calculate capture intensity (intensifiers)
    capture_intensity = (
        user_factors["religious_ideological_binding"] +
        user_factors["community_density"] +
        user_factors["economic_precarity"] +
        user_factors["family_obligations"]
    )
    
    # Normalize to 0-100 scales
    max_mobility = 23.5
    max_capture = 19
    
    normalized_mobility = (mobility / max_mobility) * 100
    normalized_capture = (capture_intensity / max_capture) * 100
    
    # Net mobility score
    # High mobility + low capture = high score
    # Low mobility + high capture = low score
    net_mobility = normalized_mobility - (normalized_capture * 0.7)
    net_mobility = max(0, min(100, net_mobility))
    
    # Identify specific tight vs loose attachment points
    tight_attachments = []
    loose_attachments = []
    
    if user_factors["religious_ideological_binding"] >= 3:
        tight_attachments.append("religious/ideological identity")
    if user_factors["community_density"] >= 3:
        tight_attachments.append("community belonging")
    if user_factors["economic_precarity"] >= 3:
        tight_attachments.append("economic survival")
    if user_factors["family_obligations"] >= 3:
        tight_attachments.append("family role/obligations")
    
    if user_factors["education_level"] >= 3:
        loose_attachments.append("intellectual/educational resources")
    if user_factors["linguistic_resources"] >= 2:
        loose_attachments.append("linguistic mobility")
    if user_factors["geographic_mobility"] >= 3:
        loose_attachments.append("geographic mobility")
    if user_factors["metacognitive_exposure"] >= 2:
        loose_attachments.append("self-reflexive capacity")
    
    # Metacognitive capacity score (ability to see own capture)
    metacog_score = (
        user_factors["education_level"] +
        user_factors["metacognitive_exposure"] +
        user_factors["cultural_hybridity"]
    ) / 11.5 * 100
    
    return {
        "net_mobility_score": net_mobility,
        "tight_attachment_points": tight_attachments,
        "loose_attachment_points": loose_attachments,
        "metacognitive_capacity": metacog_score,
        "raw_mobility": normalized_mobility,
        "raw_capture_intensity": normalized_capture
    }
```

### 2.3 Critical Interaction Effects

**Some combinations create multiplicative effects:**

```python
# DOUBLE BIND: Economic precarity + Family obligations
if (economic_precarity >= 4 and family_obligations >= 4):
    capture_multiplier = 1.5
    flag = "DOUBLE_BIND: Economic survival + caretaker role = reinforcing loop"

# FRUSTRATED MOBILITY: High education + Economic precarity
if (education_level >= 3 and economic_precarity >= 4):
    flag = "BITTER_KNOWLEDGE: Can SEE other possibilities but can't reach them"
    metacog_pain_multiplier = 1.3  # Awareness without capacity = extra suffering

# INTERNAL EXILE: Tight community + Metacognitive awareness
if (community_density >= 4 and metacognitive_exposure >= 3):
    flag = "INTERNAL_EXILE: See through community's stories but still need it"
```

### 2.4 Age-Stage Adjustments

Same topology at different life stages means different things:

```python
def adjust_for_lifestage(topology, age_bracket):
    if age_bracket in ["teens", "20s"]:
        # Economic precarity more normal/temporary at this stage
        topology["economic_precarity"] *= 0.7
        # Family obligations more developmental
        topology["family_obligations"] *= 0.8
        
    elif age_bracket in ["40s", "50s"]:
        # Economic precarity more serious (less time to recover)
        topology["economic_precarity"] *= 1.3
        # Geographic immobility more entrenched
        topology["geographic_mobility"] *= 0.6
        
    return topology
```

### 2.5 Gendered Capture Patterns

```python
def apply_gendered_capture_patterns(topology, user_context):
    """
    Descriptive of existing symbolic order, not prescriptive.
    Women face different structural capture in most cultures.
    """
    
    if user_context["gender"] == "female":
        # Family obligations often structurally higher
        if topology["family_obligations"] >= 2:
            topology["symbolic_family_pressure"] = \
                topology["family_obligations"] * 1.3
            
        # Economic precarity often higher impact
        # (wage gaps, career interruption, etc.)
        if topology["economic_precarity"] >= 3:
            topology["economic_precarity"] *= 1.2
            
    return topology
```

### 2.6 Temporal Dimension

How long someone has been in a capture affects intervention strategy:

```python
duration_effects = {
    "< 6 months": {
        "type": "acute_crisis",
        "intervention": "rapid stabilization + immediate adjacent moves"
    },
    "6-18 months": {
        "type": "adjustment_period",
        "intervention": "pattern recognition + small experiments"
    },
    "2-5 years": {
        "type": "entrenched_pattern",
        "intervention": "deeper analysis + jouissance rerouting"
    },
    "5-10 years": {
        "type": "structural_identity",
        "intervention": "identity work + gradual loosening"
    },
    "> 10 years": {
        "type": "total_institution_effect",
        "intervention": "desire adaptation likely present, very slow moves"
    }
}
```

Note: 10+ years in tight capture often means desires have adapted to constraints (sour grapes effect). The topology is internalized.

### 2.7 Situating Questionnaire Design

**NOT a census—an attachment mapper.**

**Tone:** "We need to understand where you are in your symbolic environment before we can help you map your capture. This isn't demographics—it's topology."

**Questions (15-20 total, ~5 minutes):**

**1. Educational Resources**
- What's your formal education level? [dropdown]
- Do you read/learn extensively outside formal education? [yes/no]
- Have you done serious intellectual work (writing, research, teaching)? [yes/no]

**2. Language & Culture**
- How many languages do you speak functionally? [1/2/3+]
- Did you grow up between multiple cultures? [yes/no]
- Can you code-switch between different cultural contexts? [yes/no]

**3. Geographic Experience**
- Have you lived outside your hometown/region? [never/regional/national/international]
- How many countries have you lived in for 6+ months? [0/1/2/3+]

**4. Class & Economic**
- Compared to your parents, is your economic position: [much lower/lower/same/higher/much higher]
- Current economic situation: [secure/stable/tight/precarious/survival]
- Have you worked across different class environments? [yes/no]

**5. Community Binding**
- How tightly bound are you to a specific community? [loose/moderate/tight/insular]
- Are you part of a strong religious/ideological community? [no/cultural/practicing/devout]

**6. Family Structure**
- Are you a primary caretaker for family members? [no/some/primary]
- How central is family to your daily identity? [peripheral/moderate/central]

**7. Self-Reflexive Practice**
- Have you done therapy, coaching, or deep self-work? [never/past/ongoing]
- Do you have a contemplative practice (meditation, etc.)? [no/casual/serious]
- Do you engage with philosophy/psychology/theory? [no/some/extensively]

### 2.8 Topology-Driven Analysis Strategy

Based on the calculated topology, adjust the entire analysis approach:

```python
def get_analysis_strategy(topology):
    """
    Different users need different analytical approaches
    based on their symbolic attachment topology
    """
    
    if topology["net_mobility_score"] > 70:
        # HIGH MOBILITY, LOW CAPTURE
        return {
            "approach": "sophisticated_collaborative",
            "tone": "assume metacognitive awareness",
            "language": "can use technical terms (capture, jouissance, symbolic order)",
            "move_complexity": "can propose complex, multi-step moves",
            "jouissance_detection": "user likely has some awareness already",
            "prompt_style": "analytical, less hand-holding"
        }
    
    elif topology["net_mobility_score"] > 40:
        # MODERATE MOBILITY
        return {
            "approach": "educational_exploratory",
            "tone": "build metacognitive awareness gently",
            "language": "plain language with concepts explained",
            "move_complexity": "simple adjacent moves first",
            "jouissance_detection": "need to surface hidden patterns carefully",
            "prompt_style": "supportive but probing"
        }
    
    else:
        # LOW MOBILITY, HIGH CAPTURE
        return {
            "approach": "concrete_practical",
            "tone": "very concrete, avoid abstract theory",
            "language": "everyday terms only",
            "move_complexity": "tiny, reversible experiments only",
            "jouissance_detection": "very indirect, through behavior not introspection",
            "prompt_style": "simple questions, focus on immediately possible"
        }
```

### 2.9 Context Primers by Symbolic Environment

**The analysis must be situated in the user's specific symbolic order.**

**Example: Italian Teenager (male, urban, stable class)**

```
SYMBOLIC CONTEXT:
- Age: Late teens (17-19)
- Location: Italy, urban environment
- Cultural: Catholic cultural background (even if not practicing)
- Family: Likely living with parents, strong family bonds/obligations expected
- Economic: Stable working/middle class

KEY SYMBOLIC STRUCTURES:
- Extended adolescence common (living with parents into 20s/30s normalized)
- Strong mother-son dynamics, family loyalty as core identity
- Peer group (compagnia) as crucial social structure
- University as expected path, but difficult job market creates anxiety
- Style/aesthetics/bella figura culturally important
- North/South regional identity significant
- Calcio (football) as male bonding ritual
- "Mammone" as both insult and comfortable position

TYPICAL CAPTURES AT THIS STAGE:
- Student identity (but anxious about uncertain future)
- Son in family system (comfortable but constrictive)
- Peer group member (where real identity negotiated)

AVAILABLE ADJACENT MOVES:
- Geographic (move to northern Italy for work, go abroad for study/work)
- Educational (university choice, dropout for alternative path)
- Relationship (still living at home complicates romantic partnering)
- Independence (rent apartment, but economically difficult)

JOUISSANCE PATTERNS:
- Complaining about family while depending on them
- Anxiety about future while not taking action
- Cynicism about Italy ("this country is impossible") while staying
- "Italy is broken" as both complaint and comfort
```

**Example: Middle-aged Thai Male (urban Bangkok, comfortable class)**

```
SYMBOLIC CONTEXT:
- Age: 40s-50s
- Location: Thailand, Bangkok
- Cultural: Buddhist background, respect/hierarchy important
- Economic: Comfortable middle/upper-middle class

KEY SYMBOLIC STRUCTURES:
- Kreng jai (consideration/deference) as social glue
- Sanuk (fun/enjoyment) as core value
- Face (na) and status maintenance crucial
- Age and seniority convey authority and respect
- Thai vs farang (Western) identity tension
- Family obligations continue (aging parents, children's education)
- "Jai yen" (cool heart) as cultural ideal, but urban stress high
- Second families/mia noi sometimes culturally present
- Buddhist merit-making as moral economy

TYPICAL CAPTURES AT THIS STAGE:
- Career established but potentially plateaued
- Family provider role central to identity and self-worth
- Face/status maintenance requires ongoing resources
- Caught between traditional values and modern pressures

AVAILABLE ADJACENT MOVES:
- Career: Lateral moves within Thai corporate world, consulting, start business
- Geographic: Limited (family obligations tie to Bangkok)
- Relationships: Culturally complex (divorce shameful but increasingly common)
- Spiritual: More serious Buddhist practice common at this life stage
- Leisure: Golf, cycling clubs, other sanuk activities socially acceptable

JOUISSANCE PATTERNS:
- Complaining about traffic/pollution while staying in Bangkok
- Nostalgia for "real Thailand" while enjoying urban comforts
- Stress about status maintenance while identity depends on position
- Work exhaustion while role/position central to identity
- Western cultural/sexual attraction while Thai identity remains core
```

### 2.10 Output Visualization

**Text Summary Format:**

```
YOUR SYMBOLIC ATTACHMENT TOPOLOGY

Net Mobility Score: 42/100

TIGHT ATTACHMENTS (what's holding you):
🔴 Economic survival (5/5) - High precarity, job-dependent
🔴 Family obligations (4/5) - Primary caretaker role
🟡 Community density (3/5) - Tight-knit community binding

LOOSE ATTACHMENTS (where you have mobility):
🟢 Linguistic resources (3/4) - Bilingual capacity
🟢 Metacognitive awareness (2/4) - Some self-reflective capacity
⚪ Geographic mobility (0/5) - Never left region

YOUR SITUATION: Structurally captured with some intellectual mobility

STRATEGY: Work through language/learning resources, not geographic moves
Freedom moves must respect economic and family constraints
```

**Visual Representation Options:**

1. **Radial Chart** showing attachment intensity across dimensions
2. **Mobility Space Visualization** showing constraint topology
3. **Comparative Context** ("Among urban 40-something Thai professionals, your topology is...")

---

## III. TECHNICAL ARCHITECTURE

### 3.1 Core Technology Stack

**Database: PostgreSQL + pgvector Extension**

Why this choice:
- Need relational data (users, captures, moves, events)
- Need vector similarity search (embeddings)
- pgvector adds vector capabilities directly to PostgreSQL
- Keeps architecture simple: ONE database system
- Can JOIN across vectors and relational data
- Good performance for thousands of users
- Easy to query and debug

**Setup:**
```sql
CREATE EXTENSION vector;

ALTER TABLE captures 
ADD COLUMN form_embedding vector(1536),      -- text-embedding-3-small
ADD COLUMN analysis_embedding vector(1536);

CREATE INDEX ON captures 
USING ivfflat (form_embedding vector_cosine_ops);
```

**When to graduate to dedicated vector DB:**
- 100k+ users
- Need sub-100ms similarity search
- Want distributed/managed infrastructure
- Then consider: Pinecone (easiest managed), Qdrant (fast open-source), or Weaviate (flexible)

### 3.2 Database Schema

```sql
-- Core user table
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  auth_info JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Symbolic context for each user
CREATE TABLE symbolic_contexts (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  
  -- Basic coordinates
  age_bracket TEXT,
  gender TEXT,
  country_code TEXT,
  language_code TEXT,
  urbanicity TEXT,
  economic_class TEXT,
  
  -- Cultural context (optional)
  religion_cultural TEXT,
  family_structure TEXT,
  
  -- For vector routing
  context_embedding vector(1536),
  
  created_at TIMESTAMP
);

-- Symbolic attachment topology
CREATE TABLE symbolic_topologies (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  
  -- Raw factor scores
  factors_json JSONB,
  
  -- Calculated topology
  net_mobility_score FLOAT,              -- 0-100
  tight_attachments TEXT[],
  loose_attachments TEXT[],
  metacognitive_capacity FLOAT,          -- 0-100
  raw_mobility FLOAT,
  raw_capture_intensity FLOAT,
  
  -- Interaction flags
  special_patterns TEXT[],               -- e.g., "DOUBLE_BIND", "FRUSTRATED_MOBILITY"
  
  -- Strategy assignment
  analysis_approach TEXT,
  move_complexity_level TEXT,
  
  -- For vector routing
  topology_embedding vector(1536),
  
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

-- Capture records
CREATE TABLE captures (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  domain TEXT,                           -- work/relationship/identity/etc.
  
  -- Raw user input
  raw_form_text TEXT,
  raw_symptoms_text TEXT,
  raw_longings_text TEXT,
  raw_jouissance_text TEXT,
  constraints_json JSONB,
  
  -- LLM analysis output
  llm_analysis_json JSONB,               -- full structured analysis
  capture_score FLOAT,                   -- 0-10
  
  -- Embeddings for similarity search
  form_embedding vector(1536),
  analysis_embedding vector(1536),
  
  -- Status
  status TEXT DEFAULT 'active',          -- active/resolved/superseded
  
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Real events (cracks/breakdowns/breakthroughs)
CREATE TABLE real_events (
  id UUID PRIMARY KEY,
  capture_id UUID REFERENCES captures(id),
  description TEXT,
  event_type TEXT,                       -- burnout/accident/conflict/revelation/etc.
  timestamp TIMESTAMP,
  llm_tags_json JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Freedom moves (suggested interventions)
CREATE TABLE freedom_moves (
  id UUID PRIMARY KEY,
  capture_id UUID REFERENCES captures(id),
  
  -- Move details
  move_type TEXT,                        -- internal_tweak/adjacent_form/experiment
  title TEXT,
  description TEXT,
  rationale_json JSONB,                  -- why_object_nature, why_jouissance, etc.
  risk_level TEXT,                       -- low/medium/high
  
  -- User interaction
  status TEXT DEFAULT 'suggested',       -- suggested/chosen/tried/abandoned/successful
  outcome_notes TEXT,
  tried_at TIMESTAMP,
  
  -- Embedding for move similarity
  move_embedding vector(1536),
  
  created_at TIMESTAMP DEFAULT NOW()
);

-- Reflections (longitudinal tracking)
CREATE TABLE reflections (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  capture_id UUID REFERENCES captures(id),
  
  reflection_text TEXT,
  changes_observed TEXT[],
  new_mobility_score FLOAT,
  
  created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX ON captures(user_id);
CREATE INDEX ON captures(status);
CREATE INDEX ON captures USING ivfflat (form_embedding vector_cosine_ops);
CREATE INDEX ON freedom_moves(capture_id);
CREATE INDEX ON freedom_moves(status);
CREATE INDEX ON symbolic_topologies(net_mobility_score);
CREATE INDEX ON symbolic_topologies USING GIN(tight_attachments);
```

### 3.3 LLM Integration Architecture

**Agent System Design: Master Prompt + Specialized Agents**

**Why Master Prompt First:**
1. The analysis must be holistic—jouissance only makes sense in relation to narrative + drive + object nature + Real
2. Multi-agent risks fragmentation: each sees one aspect, nobody sees the knot
3. Cheaper/faster: one LLM call vs 5-7 sequential calls
4. Easier to prompt-engineer: sophistication in ONE place

**Then Add Specialized Agents For:**
- Freedom Move Generation (uses master analysis)
- Real Event Interpretation (updates analysis based on outcomes)
- Reflection Synthesis (longitudinal patterns)

### 3.4 Master Analysis Prompt Structure

```python
def build_contextual_master_prompt(user_context, topology, user_input):
    """
    Constructs the master analysis prompt by combining:
    - Base ontology
    - Symbolic context primer (Italian teen, Thai male, etc.)
    - Topology-based strategy
    - Specific attachment considerations
    """
    
    base_ontology = """
    You are analyzing structural capture using the following ontology:
    
    CORE CONCEPTS:
    
    1. FORM: Current configuration (role, identity, situation)
    2. OBJECT NATURE: Latent capacities and possibilities within the form
    3. STRUCTURAL CAPTURE: How tightly the form is held (economic, social, narrative sanctions)
    4. THE REAL: Cracks where the form fails (symptoms, breakdowns, crises)
    5. JOUISSANCE: Hidden satisfaction in suffering (drive + narrative knot)
    6. PREHENSION: Forces moving the situation (internal drives, external winds)
    
    CRITICAL METHODOLOGICAL PRINCIPLES:
    - Analyze at BOTH drive level (libidinal circuits) AND narrative level (stories)
    - Jouissance is where drive and narrative KNOT together
    - Object nature = what could-be-otherwise in this form
    - Adjacent captures = reachable configurations that rehouse object nature differently
    - Freedom = mobility capacity, not escape from structure
    """
    
    context_primer = get_context_primer(user_context)
    
    strategy = get_analysis_strategy(topology)
    
    attachment_considerations = f"""
    ATTACHMENT TOPOLOGY FOR THIS USER:
    - Net mobility score: {topology['net_mobility_score']}/100
    - Tight attachments: {', '.join(topology['tight_attachment_points'])}
    - Loose attachments: {', '.join(topology['loose_attachment_points'])}
    - Metacognitive capacity: {topology['metacognitive_capacity']}/100
    
    ANALYTICAL STRATEGY:
    - Approach: {strategy['approach']}
    - Language level: {strategy['language']}
    - Move complexity allowed: {strategy['move_complexity']}
    - Jouissance detection method: {strategy['jouissance_detection']}
    
    CRITICAL CONSTRAINTS:
    - Only suggest moves that respect tight attachment points
    - Prioritize moves through loose attachment points
    - Calibrate language/complexity to metacognitive capacity
    - If tight economic capture: only low-cost moves
    - If tight family capture: only moves preserving obligations
    - If tight community capture: only moves avoiding exile
    """
    
    return f"""
{base_ontology}

{context_primer}

{attachment_considerations}

YOUR TASK IS INTEGRATIVE ANALYSIS ACROSS ALL LEVELS:

1. SYMBOLIC POSITION MAPPING
   - What narrative structures is this person occupying?
   - What cultural tropes/archetypes are active?
   - Where do they locate themselves in the symbolic order?

2. DRIVE ANALYSIS
   - What basic drives are evident (sexual, aggressive, survival)?
   - What objects are they seeking?
   - How is desire structured (distance, impossibility, fantasy)?

3. JOUISSANCE IDENTIFICATION (CRITICAL)
   - Where is drive knotted with narrative?
   - Where does suffering = satisfaction?
   - What contradictions suggest hidden enjoyment?
   - Look for: proud suffering, "I know it's bad but...", repeated patterns

4. OBJECT NATURE EXTRACTION
   - What capacities/skills/dispositions are implied?
   - What could-be-otherwise exists here?
   - What's being held in this form?

5. STRUCTURAL CAPTURE ASSESSMENT
   - How tight is this capture? (Score 0-10)
   - What would happen if they tried to move?
   - What stories/sanctions hold it in place?

6. REAL IDENTIFICATION
   - Where is the form cracking?
   - What symptoms/breakdowns are visible?
   - What's not working?

7. PREHENSION FORCES
   - What internal/external forces are pushing for change?
   - What winds are already blowing?

OUTPUT FORMAT: Structured JSON with all sections.

CRITICAL: The analysis of jouissance must INTEGRATE the narrative and drive levels.
Show specifically where they knot together.

Now analyze this capture:
{user_input}
"""
```

### 3.5 Freedom Move Generator Prompt

```python
def build_move_generator_prompt(analysis, topology, similar_captures):
    """
    Takes the integrated analysis and generates concrete adjacent moves
    """
    
    return f"""
You are a coach using the structural capture ontology.
You will propose small, realistic FREEDOM MOVES for the user.

CORE PRINCIPLES:
- Moves must respect existing skills, dispositions, and constraints
- Moves must REHOUSE or gently redirect jouissance (keep the charge, different structure)
- Moves must NOT be wild career flips unless strongly implied
- Propose at least one low-risk, reversible experiment

GIVEN THIS ANALYSIS:
{json.dumps(analysis, indent=2)}

TOPOLOGY CONSTRAINTS:
- Net mobility: {topology['net_mobility_score']}/100
- Tight attachments: {topology['tight_attachment_points']}
- Loose attachments: {topology['loose_attachment_points']}

SIMILAR CAPTURE PATTERNS (for reference):
{json.dumps(similar_captures, indent=2)}

GENERATE 3-4 MOVES:

1. INTERNAL TWEAK (same form, different relation)
   - Stays within current structure
   - Changes relationship to the capture
   - Very low risk

2. ADJACENT FORM SHIFT (same object nature, different capture)
   - Uses existing capacities in different structure
   - Nearby in symbolic/embedding space
   - Medium risk

3. SMALL EXPERIMENT (opens new possibilities)
   - Reversible, time-limited test
   - Low commitment
   - Generates new information

For each move, provide:
- Title (short, concrete)
- Description (specific actions)
- Why it fits object nature (which capacities it uses)
- How it handles jouissance (what charge it preserves/redirects)
- Risk level (low/medium/high)
- Concrete first steps

OUTPUT as JSON array with keys:
{{
  "title": "...",
  "move_type": "internal_tweak|adjacent_form|experiment",
  "description": "...",
  "why_object_nature": "...",
  "why_jouissance": "...",
  "risk_level": "low|medium|high",
  "first_steps": ["...", "..."]
}}
"""
```

### 3.6 System Architecture Diagram

```
┌─────────────────────────────────────────┐
│      Simple Web Portal (Frontend)       │
│      React/Svelte - Minimal Design      │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│       Backend API (FastAPI/Node)        │
│                                         │
│  ┌────────────────────────────────┐   │
│  │  Topology Calculator           │   │
│  │  (Situating Engine)            │   │
│  └────────────────────────────────┘   │
│                                         │
│  ┌────────────────────────────────┐   │
│  │  Master Analysis Agent         │   │
│  │  (Integrated Capture Mapping)  │   │
│  └────────────────────────────────┘   │
│                                         │
│  ┌────────────────────────────────┐   │
│  │  Freedom Move Generator        │   │
│  │  (Adjacent Capture Calculator) │   │
│  └────────────────────────────────┘   │
│                                         │
│  ┌────────────────────────────────┐   │
│  │  Real Event Interpreter        │   │
│  │  (Update Analysis)             │   │
│  └────────────────────────────────┘   │
│                                         │
│  ┌────────────────────────────────┐   │
│  │  Reflection Synthesizer        │   │
│  │  (Longitudinal Patterns)       │   │
│  └────────────────────────────────┘   │
└─────────────────┬───────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────┐
│     PostgreSQL + pgvector               │
│                                         │
│  Tables:                                │
│  - users                                │
│  - symbolic_contexts                    │
│  - symbolic_topologies                  │
│  - captures (with embeddings)           │
│  - real_events                          │
│  - freedom_moves (with embeddings)      │
│  - reflections                          │
│                                         │
│  Vector Indexes:                        │
│  - form_embedding similarity            │
│  - topology_embedding similarity        │
│  - move_embedding similarity            │
└─────────────────────────────────────────┘
```

### 3.7 Workflow Example

**User Completes Capture Form:**

```python
# 1. User submits capture form
form_data = {
    "form_text": "I'm a lonely divorced truck driver...",
    "symptoms": "Constant loneliness, thinking about Thailand...",
    "longings": "Connection, adventure, escape...",
    "jouissance_hints": "I kind of like the independence...",
    "constraints": {"income": "stable", "location": "midwest_us"}
}

# 2. Get embeddings
form_embedding = get_embedding(form_data["form_text"])

# 3. Call master analysis agent
analysis = await master_analysis_agent(
    user_context=user.symbolic_context,
    topology=user.topology,
    form_data=form_data
)

# 4. Store in database with embeddings
capture_id = db.insert_capture({
    "user_id": user.id,
    "raw_form_text": form_data["form_text"],
    "form_embedding": form_embedding,
    "llm_analysis_json": analysis,
    "capture_score": analysis["capture_score"],
    "created_at": now()
})

# 5. Find similar captures in vector DB
similar_captures = db.query("""
    SELECT c.*, sc.country_code, st.net_mobility_score
    FROM captures c
    JOIN symbolic_contexts sc ON c.user_id = sc.user_id
    JOIN symbolic_topologies st ON c.user_id = st.user_id
    WHERE 
      c.form_embedding <=> %s < 0.3
      AND st.context_embedding <=> %s < 0.4
    ORDER BY c.form_embedding <=> %s
    LIMIT 10
""", [form_embedding, user.topology.embedding, form_embedding])

# 6. Generate freedom moves
moves = await freedom_move_generator(
    analysis=analysis,
    topology=user.topology,
    similar_patterns=similar_captures
)

# 7. Store moves
for move in moves:
    move_embedding = get_embedding(move["description"])
    db.insert_move({
        "capture_id": capture_id,
        "move_type": move["move_type"],
        "title": move["title"],
        "description": move["description"],
        "rationale_json": move,
        "risk_level": move["risk_level"],
        "move_embedding": move_embedding
    })

# 8. Return to user
return {
    "capture_profile": analysis,
    "freedom_moves": moves
}
```

---

## IV. USER JOURNEY & PRODUCT EXPERIENCE

### 4.1 Onboarding Flow

```
1. WELCOME
   "Capture Lab helps you see where you're structurally stuck 
    and maps realistic paths to more alive configurations."
   
   ↓

2. SITUATING (Topology Calculator)
   "First, we need to understand where you are in your symbolic environment.
    This isn't demographics—it's topology."
    
   [15-20 question form as specified in Section 2.7]
   
   ↓

3. TOPOLOGY RESULTS
   Display:
   - Net mobility score
   - Tight attachment points (what's holding you)
   - Loose attachment points (where you have space)
   - Visual representation
   
   "Here's your structural position. This will guide what moves 
    are actually available to you."
   
   ↓

4. DOMAIN SELECTION
   "Which area of your life feels most captured right now?"
   
   Options:
   - Work/Career
   - Relationships
   - Identity/Self
   - Community/Belonging
   - [Future: Travel, Learning, Health]
   
   ↓

5. BEGIN CAPTURE MAPPING
```

### 4.2 Capture Mapping Flow

**Screen 1: Describe Your Situation (Form)**

```
In 3-10 sentences, describe the role or situation where you feel stuck.

Be specific. Instead of "my job," describe:
- What you actually do
- How long you've been doing it
- What it requires of you
- What it prevents

[Large text area]
```

**Screen 2: What's Not Working (Real/Cracks)**

```
What feels wrong, painful, or dead in this situation?

Are there repeating problems or crises?
Times when you thought "I can't keep doing this"?
What breaks down?

[Large text area]
```

**Screen 3: Longings & Fantasies (Object Nature Glimpses)**

```
If things could be different, what do you catch yourself daydreaming about?

Include even things that feel:
- Unrealistic
- Embarrassing
- Impossible given your constraints
- Contradictory to what you "should" want

[Large text area]
```

**Screen 4: Constraints & Context**

```
What are your actual constraints?

□ Income needs: [slider from survival to flexible]
□ Location: [text field]
□ Dependents: [text field]
□ Health limitations: [text field]
□ Time horizon: How urgently do you need change? [soon/moderate/patient]
□ Risk tolerance: [conservative/moderate/high]
```

**Screen 5: The Secret Glow (Jouissance)**

```
This might seem strange, but it's crucial:

What do you SECRETLY LIKE about this situation, even though you also hate it?

Where's the weird "charge"?
What would you actually miss if it were gone?
What does this situation prove about you?

It's okay if this feels uncomfortable to admit.

[Large text area]

[Optional: Skip this question - we'll infer it]
```

**Screen 6: Processing**

```
[Animation/loading state]

We're analyzing your capture across multiple dimensions:
✓ Mapping your symbolic position
✓ Identifying object nature
✓ Detecting jouissance patterns
✓ Assessing structural capture
✓ Finding Real cracks
✓ Calculating adjacent possibilities

This takes 30-60 seconds...
```

### 4.3 Capture Profile Display

```
YOUR CAPTURE PROFILE

FORM SUMMARY:
[2-3 sentence summary of their situation]

OBJECT NATURE (What This Form Contains):
• [Capacity 1]: [Description]
• [Capacity 2]: [Description]
• [Capacity 3]: [Description]
• [Capacity 4]: [Description]
• [Capacity 5]: [Description]

"These are real capacities that could be housed in different structures."

STRUCTURAL CAPTURE: [Score]/10  [High/Medium/Low]

Why this capture is tight:
• [Economic sanction]
• [Social sanction]
• [Narrative sanction]

JOUISSANCE PATTERN:
[Named pattern with description]

"This is where your suffering and satisfaction knot together. 
Any new form will need to address this, or you'll recreate 
the same pattern elsewhere."

THE REAL (Where It's Cracking):
• [Symptom/breakdown 1]
• [Symptom/breakdown 2]
• [Symptom/breakdown 3]

FORCES IN MOTION (Prehension):
Internal: [Drive/desire description]
External: [Economic/cultural/biological forces]

[Button: "Show Me Possible Moves"]
```

### 4.4 Freedom Moves Display

```
ADJACENT CAPTURES
(Where You Can Actually Move From Here)

Based on your topology, object nature, and constraints, 
here are realistic moves:

┌─────────────────────────────────────┐
│ MOVE 1: [Title]                     │
│ Type: Internal Tweak                │
│ Risk: 🟢 Low                        │
├─────────────────────────────────────┤
│ [Concrete description]              │
│                                     │
│ Why this fits your object nature:  │
│ [Uses X, Y, Z capacities]          │
│                                     │
│ How this handles your jouissance:  │
│ [Preserves the charge of X but     │
│  in a less isolating structure]    │
│                                     │
│ First steps:                        │
│ 1. [Concrete action]                │
│ 2. [Concrete action]                │
│                                     │
│ [Try This Move] [Save For Later]   │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ MOVE 2: [Title]                     │
│ Type: Adjacent Form                 │
│ Risk: 🟡 Medium                     │
├─────────────────────────────────────┤
│ [Details as above]                  │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ MOVE 3: [Title]                     │
│ Type: Small Experiment              │
│ Risk: 🟢 Low                        │
├─────────────────────────────────────┤
│ [Details as above]                  │
└─────────────────────────────────────┘
```

### 4.5 Tracking & Reflection Flow

**After 2-4 weeks, prompt:**

```
TIME TO CHECK IN

What happened with your capture?

□ I tried [Move Title]
  → What actually happened?
  → How did it feel?
  → What surprised you?
  
□ I didn't try any moves
  → What got in the way?
  → Did anything else change?
  
□ Something unexpected happened (Real event)
  → [Describe]

How does your original capture feel now?
□ Same
□ Tighter
□ Slightly looser
□ Completely broken
□ I'm in a different configuration now

[Submit Reflection]
```

**System Response:**

```
REFLECTION PROCESSED

Your mobility score has [increased/decreased/stayed same]: 
[Old Score] → [New Score]

[If tried moves successfully:]
Nice—you're maintaining mobility capacity. 
This is what freedom looks like: the ability to keep moving.

[If stuck in same capture:]
This capture might be tighter than we initially assessed.
Let's look at your loose attachment points again and 
find even smaller moves.

[If Real event reported:]
This crack might be an opening. Let's map what's possible now.

[Button: "Generate New Moves"]
[Button: "Map A Different Capture"]
```

### 4.6 Longitudinal View

```
YOUR MOBILITY HISTORY

Timeline of captures and shifts:

JAN 2025: Lonely truck driver → Thailand fantasy
Capture Score: 8/10
Mobility: 42/100
Tight Points: Economic, Geographic, Relational

→ Tried: Online driver community (low risk)
→ Result: Reduced isolation, found logistics coordinator opportunity

JUN 2025: Remote logistics coordinator
Capture Score: 6/10  [↓ from 8]
Mobility: 58/100  [↑ from 42]
Loosened: Geographic partially, economic slightly

→ Tried: 3-week Thailand trip (experiment)
→ Result: Fantasy partially dissolved, found local climbing community

DEC 2025: Outdoor education coordinator
Capture Score: 4/10  [↓ from 6]
Mobility: 65/100  [↑ from 58]
Using: Same discipline + solitude-tolerance, new social structure

ANALYSIS:
You've maintained mobility capacity.
You shifted captures 3 times in 1 year.
Each move used existing object nature differently.
This is successful freedom: ongoing movement, not arrival.

Your loose attachment points (education, metacognition) 
have been the routes of change.

Your tight attachment point (economic precarity) has 
loosened through the shifts.
```

---

## V. KEY ALGORITHMIC INNOVATIONS

### 5.1 Symbolic Attachment Topology Calculator

**Innovation:** Quantitatively maps structural binding across multiple dimensions before any capture analysis.

**Why Novel:**
- Nobody else treats education, class, geography, etc. as mobility indicators rather than just demographics
- Calculates interaction effects (e.g., high education + high economic precarity = "bitter knowledge")
- Adjusts entire analysis strategy based on calculated topology
- Enables context-appropriate suggestions (doesn't suggest "travel" to someone with caretaker obligations)

**IP Potential:** "System and method for calculating symbolic attachment topology to determine structural mobility constraints in life configuration systems"

### 5.2 Integrated Drive + Narrative Analysis

**Innovation:** Analyzes both conscious narratives and unconscious drive circuits, identifying where they knot together (jouissance).

**Why Novel:**
- Standard tools only see conscious goals or revealed preferences
- This detects unconscious satisfactions that keep captures in place
- Two-layer analysis: start with drives, then add narrative structures
- Explicitly identifies contradictions between stated goals and chosen strategies

**Technical Implementation:**
- LLM prompted to analyze at both levels simultaneously
- Detect linguistic patterns: "I hate this but...", proud suffering, repeated contradictions
- Flag when proposed solutions structurally reproduce the problem

### 5.3 Embedding-Based Adjacency Calculation

**Innovation:** Uses semantic embedding space to measure "distance" between life configurations and calculate reachable adjacent captures.

**Why Novel:**
- Standard recommenders find similar-to-current (reinforcement)
- This finds nearby-but-different (mobility)
- Uses vector similarity to determine what moves are actually accessible given current symbolic position
- Can query: "Find captures that use similar object nature but in different structures"

**Technical Implementation:**
```python
# Find adjacent captures (NOT similar captures)
similar_object_nature = db.query("""
    SELECT c.* 
    FROM captures c
    WHERE 
      -- Similar object nature (similar capacities)
      c.analysis_embedding->'object_nature' <=> %s < 0.4
      AND
      -- But DIFFERENT capture structure (different form)
      c.form_embedding <=> %s > 0.5
    LIMIT 20
""", [current_object_nature_embedding, current_form_embedding])
```

### 5.4 Capture-Aware Recommender System

**Innovation:** Optimizes for mobility capacity rather than satisfaction within current form.

**Why Novel:**

**Traditional recommenders:**
- Objective: max(satisfaction | current_state)
- Method: Collaborative/content filtering
- Result: Deeper capture in current form

**Capture Lab:**
- Objective: max(mobility_capacity)
- Method: Topology-aware adjacency calculation
- Result: Maintained capacity to shift between forms

**Comparison:**
```
TRADITIONAL:
Current behavior → Find similar → Recommend similar → Reinforcement loop

CAPTURE LAB:
Current capture → Extract object nature → Calculate adjacencies 
→ Respect topology → Recommend movement → Mobility maintained
```

### 5.5 Processual Success Metrics

**Innovation:** Measures capacity to shift, not arrival at ideal state.

**Why Novel:**
- Most tools measure: "Did user reach goal?"
- This measures: "Can user still move when needed?"
- Success = 3-4 capture shifts over 2 years, not "found perfect job"
- Longitudinal mobility tracking instead of goal achievement

**Metrics Tracked:**
- Number of successful capture shifts
- Time between moves (neither too fast nor too slow)
- Mobility score trajectory
- Which loose attachment points enabled movement
- Whether moves used object nature effectively

### 5.6 Real/Breakdown Integration

**Innovation:** Treats breakdowns as data, not noise.

**Why Novel:**
- Standard systems treat "sudden preference changes" as anomalies
- This predicts and models breakdown as part of capture lifecycle
- Crack events signal when to intervene, not failures of the system
- Real events update the analysis automatically

---

## VI. SAFETY, ETHICS & BOUNDARIES

### 6.1 Core Ethical Principles

**1. No Hard Prescriptions**
- Everything framed as "experiments" or "options," never imperatives
- User always retains agency and decision-making
- Moves are suggested, not commanded

**2. Explicit Risk Transparency**
- All moves labeled low/medium/high risk
- High-risk moves (quitting job, leaving relationship, moving country) include explicit warnings
- Consequences clearly stated

**3. Domain Boundaries**
**MVP AVOIDS:**
- Acute mental health crises (suicidal ideation, psychosis)
- Self-harm situations
- Domestic abuse scenarios
- Active addiction crises

**If these appear, system switches to:**
```
"What you're describing is beyond the scope of this tool.
This requires immediate professional support.

Here are resources:
[Crisis hotline numbers]
[Therapist directories]
[Emergency services]

Please reach out to these services now."
```

**4. Data Privacy**
- Store minimum PII necessary
- Clear data deletion options
- Transparent about what's stored and why
- No sharing of user data with third parties
- Explicit consent for any research use

### 6.2 Content Moderation

**The system should refuse to:**
- Encourage harmful behavior (even if user requests it)
- Suggest moves that violate laws
- Recommend abandoning dependents without alternatives
- Support addictive patterns
- Validate abuse of others

**The system should flag for human review:**
- Mentions of self-harm
- Domestic violence indicators
- Exploitation situations
- Extreme economic precarity with no safety net

### 6.3 Jouissance Without Shame

**Critical Design Principle:**
- Identifying jouissance can feel exposing/shameful
- UI must normalize this: "Everyone has these patterns"
- Frame as psychological reality, not moral failure
- Option to skip jouissance question (system infers it)
- Language: curious, not judgmental

**Example Good Language:**
"It might seem strange, but most captures have a hidden satisfaction—something we secretly like even though we also hate it. This isn't bad; it's just how humans work. If we can see it, we can reroute it."

**Example Bad Language:**
"You're obviously getting something out of staying stuck. What are you really afraid of?"

### 6.4 Cultural Sensitivity

**The system must:**
- Use culturally-situated analysis (context primers)
- Not impose Western individualist values on collectivist cultures
- Respect religious/spiritual frameworks when present
- Acknowledge when cultural moves are unavailable
- Never suggest exile from community unless user explicitly seeks it

**Example:**
Don't suggest to Thai user: "Just tell your family you're not going to the temple anymore"
Do suggest: "Find Buddhist practice that fits your questioning" or "Explore different wat (temple) communities"

### 6.5 Economic Reality

**The system must:**
- Never suggest moves that require resources user doesn't have
- Explicitly name economic constraints
- Prioritize low-cost/no-cost moves for high economic precarity
- Acknowledge when class position limits options
- Not gaslight about economic reality with "mindset" rhetoric

**Example Good:**
"Your economic precarity (5/5) means geographic moves aren't currently realistic. We'll focus on moves that maintain your income while shifting the structure."

**Example Bad:**
"Have you considered that your 'scarcity mindset' is what's really holding you back?"

---

## VII. DEVELOPMENT ROADMAP

### Phase 1: MVP (3-4 months)
**Goal:** Prove core concept with Work/Career domain only

**Features:**
- Symbolic attachment topology calculator
- Basic capture mapping (one domain: work)
- Master analysis prompt (sophisticated, well-tested)
- Freedom move generation (3-4 moves per capture)
- Simple web UI (forms → analysis → moves)
- PostgreSQL + pgvector for storage
- Manual review of all AI outputs initially

**Success Metrics:**
- 50-100 beta users complete topology + capture mapping
- Topology calculator produces useful insights (user validation)
- Capture profiles feel accurate (user validation)
- Freedom moves are actually tried (>30% attempt at least one)
- Moves respect constraints (no economically impossible suggestions)

**Technical Deliverables:**
- Working topology calculator with all factors
- Context primer library (5-10 common contexts)
- Master analysis prompt (refined through testing)
- Move generator prompt (refined through testing)
- Database schema implemented
- Basic frontend (minimal but functional)

---

### Phase 2: Multi-Domain + Refinement (4-6 months)
**Goal:** Expand domains, improve jouissance detection, add reflection loop

**New Features:**
- Additional domains: Relationships, Identity, Community
- Improved jouissance prompting (A/B tested)
- Reflection system (check-ins, outcome tracking)
- Longitudinal view (capture history timeline)
- Visual topology representations
- Comparative context ("among similar users...")

**Improvements:**
- Interaction effect detection (double binds, frustrated mobility)
- Age-stage adjustments to topology
- Gendered capture pattern recognition
- Better move embedding similarity
- Cross-domain analysis ("how does work capture affect relationship capture?")

**Success Metrics:**
- Users map multiple captures across domains
- Jouissance detection accuracy improves (user validation)
- Users return for reflection check-ins (>40% return after 2-4 weeks)
- Mobility scores tracked longitudinally
- At least 20% of users show successful capture shifts

---

### Phase 3: Scale + Ontology Layer (6-8 months)
**Goal:** Build pattern libraries, enable cross-user learning, optimize performance

**New Features:**
- Archetypal capture library (common patterns by context)
- Transition map (common moves within each symbolic order)
- Cross-cultural learning ("how do people in other contexts solve this?")
- Advanced similarity search (find users with similar topologies)
- Anonymized aggregate insights
- API for researchers/partners

**Technical Improvements:**
- Migrate to dedicated vector DB if needed (Pinecone/Qdrant)
- Fine-tune embeddings on domain-specific data
- Optimize prompt chains for cost/speed
- Add real-time collaboration features
- Build internal analytics dashboard

**Research Integration:**
- Partner with universities for validation studies
- Collect longitudinal outcome data
- Build evidence base for approach
- Publish methodology papers

**Success Metrics:**
- 10,000+ users across diverse contexts
- Archetypal capture library covers 80% of common patterns
- Evidence of successful long-term mobility (2+ year tracking)
- Published research validating approach
- Revenue model validated

---

### Phase 4: Ecosystem (Long-term)
**Goal:** Become platform for structural mobility across contexts

**Expansions:**
- Additional domains: Travel, Learning, Health, Spirituality
- Coach/therapist interface (professionals using Capture Lab with clients)
- Community features (anonymized capture sharing)
- Integration with other tools (career platforms, dating apps, etc.)
- Mobile apps (iOS/Android)
- International expansion (more context primers)

**Business Model Options:**
- Subscription for individuals ($10-20/month)
- Professional tier for coaches/therapists ($50-100/month)
- Research partnerships
- Corporate applications (organizational capture analysis)
- Licensing technology to other platforms

---

## VIII. TECHNICAL SPECIFICATIONS

### 8.1 Technology Choices

**Frontend:**
- Framework: React or Svelte (lean, fast)
- Styling: Tailwind CSS (utility-first, minimal bundle)
- State: Zustand or React Context (simple state management)
- Hosting: Vercel or Netlify (easy deployment, good performance)

**Backend:**
- Framework: FastAPI (Python) or Express (Node.js)
- FastAPI preferred for:
  - Easy async/await
  - Good type hints
  - Fast
  - Python ecosystem for ML/AI work
- Authentication: Supabase Auth or Auth0
- Hosting: Railway, Render, or AWS ECS

**Database:**
- PostgreSQL 15+ with pgvector extension
- Hosting: Supabase, Railway, or AWS RDS
- ORM: SQLAlchemy (Python) or Prisma (Node)

**LLM Provider:**
- OpenAI (GPT-4 for analysis, GPT-3.5 for simpler tasks)
- Anthropic Claude (for comparison/fallback)
- Embeddings: text-embedding-3-small (1536 dimensions)

**Infrastructure:**
- Version control: GitHub
- CI/CD: GitHub Actions
- Monitoring: Sentry for errors, PostHog for analytics
- Logging: Structured JSON logs to AWS CloudWatch or Datadog

### 8.2 Performance Targets

**Response Times:**
- Topology calculation: < 2 seconds
- Master analysis: 30-60 seconds (inform user this takes time)
- Move generation: 20-40 seconds
- Vector similarity search: < 200ms

**Cost Targets (per user per month):**
- LLM costs: $0.50-2.00 (depending on usage)
- Database: $0.10
- Hosting: $0.05
- Total: ~$0.65-2.15

**Scale Targets:**
- MVP: 100-1000 users
- Phase 2: 1000-10,000 users
- Phase 3: 10,000-100,000 users

### 8.3 API Structure

**Core Endpoints:**

```
POST /api/topology/calculate
- Input: Questionnaire responses
- Output: Topology object

POST /api/capture/create
- Input: Capture form data + topology_id
- Output: Capture profile + analysis

GET /api/capture/:id
- Output: Full capture with analysis

POST /api/moves/generate
- Input: capture_id
- Output: Array of freedom moves

POST /api/reflection/create
- Input: capture_id, reflection_text, outcomes
- Output: Updated capture + new mobility score

GET /api/history/:user_id
- Output: Longitudinal mobility history
```

---

## IX. COMPETITIVE POSITIONING

### 9.1 What This Is NOT

**Not Therapy:**
- No diagnosis
- No treatment plans
- Not a substitute for mental health care

**Not Life Coaching:**
- Not about "finding your purpose"
- Not about goal achievement
- Not motivational

**Not a Habit Tracker:**
- Not optimizing current behavior
- Not about streaks or consistency
- Not reinforcing existing patterns

**Not Career Counseling:**
- Not just job matching
- Not resume building
- Not interview prep

### 9.2 What This IS

**A Structural Mobility Optimizer:**
- Maps where you are in symbolic order
- Shows what's actually capturing you
- Calculates realistic adjacent moves
- Tracks your capacity to shift between configurations
- Maintains freedom as ongoing movement

**Best Analogy:**
"Capture Lab is like a CT scan for your life configuration + GPS for adjacent possibilities. It shows you where you are structurally and what moves are actually reachable from your position."

### 9.3 Competitive Advantages

**vs. AI Life Coaches (majority of market):**
- They: Generic advice, no structural analysis
- Us: Sophisticated topology + drive analysis + adjacency calculation

**vs. Career/Relationship Apps:**
- They: Optimize within current form (better matches, better jobs)
- Us: Help shift the form itself when it's deadening

**vs. Therapy/Coaching:**
- They: Expensive, slow, requires ongoing relationship
- Us: Scalable, on-demand, technology-augmented
- (Not replacement—complementary)

**vs. Personality Tests:**
- They: Static traits ("You are Type X")
- Us: Dynamic positions ("You're currently here, could move there")

### 9.4 Market Positioning

**Primary Users:**
- Age 25-55
- Feeling structurally stuck (not acutely in crisis)
- Some metacognitive awareness or education
- Ability to pay $10-20/month
- In cultures where individual life configuration choice exists

**Secondary Users:**
- Coaches/therapists using it with clients
- HR/talent development professionals
- Researchers studying life transitions
- Career counselors

**Geographic Priority:**
- Start: English-speaking (US, UK, Canada, Australia)
- Phase 2: Europe (particularly Nordic, Germanic countries—high education, English fluency)
- Phase 3: Asia (Japan, Korea, Singapore, Thailand—growing individual choice contexts)

---

## X. OPEN QUESTIONS & AREAS FOR RESEARCH

### 10.1 Technical Questions

1. **Embedding Quality:**
   - Are off-the-shelf embeddings sufficient, or do we need fine-tuning?
   - Should we train domain-specific embeddings on capture data?

2. **Prompt Stability:**
   - How much do prompt responses vary across temperature settings?
   - What's the reliability of jouissance detection?

3. **Vector Search Optimization:**
   - What's the right similarity threshold for "adjacent" captures?
   - How to weight different embedding dimensions?

4. **Longitudinal Tracking:**
   - How long until we can detect mobility patterns reliably?
   - What's the right check-in frequency?

### 10.2 Product Questions

1. **Jouissance UX:**
   - What's the best way to ask about jouissance without creating shame?
   - Optional vs. required question?

2. **Move Presentation:**
   - How many moves to show? (We said 3-4, but should it be adaptive?)
   - How to handle users who never try moves?

3. **Pricing:**
   - Freemium model? (Free topology, paid for full analysis)
   - One-time payment per capture or subscription?

4. **Community Features:**
   - Should users see anonymized similar captures?
   - Value of community vs. privacy concerns?

### 10.3 Research Questions

1. **Validity:**
   - Can LLMs actually detect jouissance reliably?
   - Does the topology calculator predict mobility outcomes?

2. **Outcomes:**
   - What percentage of users successfully shift captures?
   - What factors predict successful mobility?
   - Do moves that address jouissance work better?

3. **Cultural Variation:**
   - How much do capture patterns vary by culture?
   - Do some symbolic orders enable more mobility?

4. **Long-term Effects:**
   - Does using this tool increase long-term mobility capacity?
   - Are there any negative effects (e.g., chronic dissatisfaction)?

---

## XI. SUCCESS CRITERIA

### 11.1 Product Success

**User Engagement:**
- 70%+ complete topology questionnaire
- 60%+ complete full capture mapping
- 40%+ return for reflection check-in
- 30%+ try at least one suggested move

**User Satisfaction:**
- 80%+ say topology feels accurate
- 75%+ say capture profile resonates
- 60%+ say moves feel realistic given constraints
- 50%+ report moves were helpful

**Behavioral Outcomes:**
- 20%+ show successful capture shift within 6 months
- 40%+ show mobility score improvement
- 10%+ make major life changes they attribute to the tool
- 60%+ report increased awareness of their capture

### 11.2 Business Success

**Phase 1 (MVP):**
- 100+ users complete full flow
- 5+ detailed testimonials/case studies
- Evidence that concept works as intended
- Investor/partner interest

**Phase 2 (Growth):**
- 1,000+ users
- $5-10k MRR
- Positive unit economics (LTV > 3x CAC)
- Retention > 50% at 3 months

**Phase 3 (Scale):**
- 10,000+ users
- $50-100k MRR
- Strategic partnerships (coaches, therapists, HR platforms)
- Research validating approach

### 11.3 Impact Success

**Individual Level:**
- Users report feeling less stuck
- Users maintain capacity to shift when needed
- Users understand their captures better
- Users make more intentional life choices

**Systemic Level:**
- Create new vocabulary/framework for talking about structural capture
- Influence how other tools think about recommendation
- Contribute to research on life transitions
- Build evidence base for mobility-oriented approaches

---

## XII. NEXT STEPS TO BEGIN BUILDING

### 12.1 Immediate Actions (Week 1-2)

1. **Set up development environment**
   - GitHub repo
   - Local PostgreSQL + pgvector
   - Choose and set up frontend framework
   - Choose and set up backend framework
   - OpenAI API access

2. **Build topology calculator**
   - Implement questionnaire (simple form)
   - Implement calculation algorithm
   - Create basic result display
   - Test with 10-20 manual test cases

3. **Create context primer library**
   - Write 5-10 context primers (start with common ones)
   - Format for prompt injection
   - Test that they affect analysis appropriately

4. **Draft master analysis prompt**
   - Implement full ontology explanation
   - Add context primer injection
   - Add topology-based strategy injection
   - Test with various inputs

### 12.2 Sprint 1 (Week 3-4)

1. **Database schema implementation**
   - Create all tables
   - Set up pgvector extension
   - Implement embedding storage
   - Write basic CRUD operations

2. **Master analysis agent**
   - Finalize prompt structure
   - Implement API call handling
   - Test with diverse capture descriptions
   - Iterate on prompt based on results

3. **Basic UI for capture mapping**
   - Form for capture input
   - Display of analysis results
   - Simple, clean design

### 12.3 Sprint 2 (Week 5-6)

1. **Freedom move generator**
   - Implement move generation prompt
   - Implement vector similarity search
   - Generate and display moves
   - User can save/select moves

2. **End-to-end flow**
   - Topology → Capture → Moves
   - All connected and working
   - Data persisting correctly

3. **Alpha testing**
   - 5-10 test users
   - Gather qualitative feedback
   - Iterate on prompts and UX

### 12.4 Sprint 3-4 (Week 7-10)

1. **Refinement based on alpha**
   - Fix issues discovered
   - Improve prompt quality
   - Enhance UI/UX

2. **Reflection system**
   - Check-in prompts
   - Outcome tracking
   - Mobility score updates

3. **Beta launch**
   - 50-100 beta users
   - Marketing/outreach
   - Support system

### 12.5 Post-Beta (Week 11+)

1. **Data analysis**
   - What's working?
   - What's not?
   - User feedback themes

2. **Iteration**
   - Improve weakest elements
   - Add requested features
   - Optimize performance

3. **Prepare for public launch**
   - Polish UI
   - Create marketing site
   - Pricing model
   - Support infrastructure

---

## XIII. CONCLUSION

**Capture Lab is a genuinely novel application of process ontology, hermeneutics, and psychoanalytic theory to the practical problem of life configuration mobility.**

It's built on the insight that:
- We're always captured in some structure (no escape from the symbolic order)
- Freedom = capacity to shift between captures, not liberation from them
- Current tools optimize for stasis; this optimizes for mobility
- LLMs can be used as structural imaging tools via their semantic embeddings
- Topology must be calculated before analysis
- Jouissance must be identified and rerouted, not eliminated

**The technical innovation is using semantic embeddings to map the symbolic order and calculate adjacency between life configurations, guided by a sophisticated understanding of structural capture.**

**The product innovation is a mobility optimizer rather than a static capture optimizer—a fundamentally different objective function.**

**The philosophical innovation is operationalizing process ontology into a practical tool for navigating between temporary forms.**

This is buildable, testable, and scalable. The MVP can be functional in 3-4 months with a small team.

The real question is: Can LLMs actually do the sophisticated hermeneutic work we're asking of them? That's what the MVP will prove or disprove.

---

**END OF PROJECT OVERVIEW**

---

## APPENDIX: Key Terminology

**Adjacency**: Nearness in embedding/symbolic space; what configurations are reachable from current position

**Capture**: A form held narrowly/rigidly relative to its object nature

**Form**: Current configuration (role, identity, situation)

**Jouissance**: Hidden satisfaction in suffering; where drive and narrative knot together

**Mobility**: Capacity to shift between captures when needed

**Object Nature**: Latent capacities and possibilities within a form; what-could-be-otherwise

**Prehension**: Forces moving a situation (internal drives, external winds)

**The Real**: Cracks where the form fails (symptoms, breakdowns, crises)

**Structural Capture**: How tightly a form is held (economic, social, narrative sanctions)

**Symbolic Order**: The cultural/linguistic/narrative structures that organize meaning and possibility

**Topology**: Map of attachment points showing where someone is bound vs. where they have mobility