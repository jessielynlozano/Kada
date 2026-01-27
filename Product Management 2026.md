```mermaid
graph TB
    Goal[<b>MAIN GOAL</b><br/>Stabilize Product Management Team<br/>Ensure Continuity & Sustainability]
    
    Goal --> P1[<b>PROBLEM 1</b><br/>High Attrition Rate]
    Goal --> P2[<b>PROBLEM 2</b><br/>Execution Bottlenecks]
    
    P1 --> P1A[MSes struggle to<br/>navigate PM role]
    P1 --> P1B[Motivation loss]
    
    P2 --> P2A[Engineering tasks<br/>taking too long]
    P2 --> P2B[Miscommunication &<br/>lack of alignment]
    
    P1A --> S1[<b>SOLUTION SET 1</b><br/>Knowledge Management]
    P1B --> S1
    
    P2A --> S2[<b>SOLUTION SET 2</b><br/>Execution Excellence]
    P2B --> S2
    
    S1 --> S1A[Enhanced Onboarding]
    S1 --> S1B[Product Wiki]
    S1 --> S1C[Standardized Templates]
    S1 --> S1D[Sprint Standardization]
    S1 --> S1E[Data-based Decisions]
    
    S2 --> S2A[Clear Product Roadmap]
    S2 --> S2B[Hire Part-time Engineer]
    S2 --> S2C[Capacity Declaration]
    S2 --> S2D[Org-wide Visibility]
    S2 --> S2E[Meeting Re-alignment]
    
    style Goal fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    style P1 fill:#E74C3C,stroke:#C0392B,stroke-width:2px,color:#fff
    style P2 fill:#E74C3C,stroke:#C0392B,stroke-width:2px,color:#fff
    style S1 fill:#27AE60,stroke:#1E8449,stroke-width:2px,color:#fff
    style S2 fill:#27AE60,stroke:#1E8449,stroke-width:2px,color:#fff
    style P1A fill:#EC7063,stroke:#C0392B,stroke-width:1px
    style P1B fill:#EC7063,stroke:#C0392B,stroke-width:1px
    style P2A fill:#EC7063,stroke:#C0392B,stroke-width:1px
    style P2B fill:#EC7063,stroke:#C0392B,stroke-width:1px
    style S1A fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S1B fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S1C fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S1D fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S1E fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S2A fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S2B fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S2C fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S2D fill:#52BE80,stroke:#1E8449,stroke-width:1px
    style S2E fill:#52BE80,stroke:#1E8449,stroke-width:1px
```

```mermaid
graph TB
    subgraph Discovery["🔍 DISCOVERY"]
        D1["Identify problem/opportunity<br/><b>PM</b>"]
        D2["Conduct user interviews<br/><b>PM + Design</b>"]
        D3["Market & competitor research<br/><b>PM</b>"]
        D4["Assess technical feasibility<br/><b>Engineering</b>"]
        D5["Define success metrics<br/><b>PM</b>"]
    end

    subgraph Strategy["🎯 STRATEGY"]
        S1["Develop product vision<br/><b>PM</b>"]
        S2["Create product roadmap<br/><b>PM</b>"]
        S3["Prioritize features<br/><b>PM</b>"]
        S4["Estimate design effort<br/><b>Design</b>"]
        S5["Estimate engineering effort<br/><b>Engineering</b>"]
        S6["Create business case<br/><b>PM</b>"]
    end

    subgraph Planning["📋 PLANNING"]
        P1["Write PRD<br/><b>PM</b>"]
        P2["Create user flows<br/><b>Design</b>"]
        P3["Create wireframes<br/><b>Design</b>"]
        P4["Design system architecture<br/><b>Engineering</b>"]
        P5["Plan sprints<br/><b>PM</b>"]
        P6["Define acceptance criteria<br/><b>PM</b>"]
    end

    subgraph Design["🎨 DESIGN"]
        DE1["Create prototypes<br/><b>Design</b>"]
        DE2["Conduct usability testing<br/><b>Design</b>"]
        DE3["Create high-fidelity designs<br/><b>Design</b>"]
        DE4["Review designs for feasibility<br/><b>Engineering</b>"]
        DE5["Validate against requirements<br/><b>PM</b>"]
        DE6["Prepare design handoff<br/><b>Design</b>"]
    end

    subgraph Development["💻 DEVELOPMENT"]
        DV1["Build features<br/><b>Engineering</b>"]
        DV2["Conduct code reviews<br/><b>Engineering</b>"]
        DV3["Write tests<br/><b>Engineering</b>"]
        DV4["Design QA<br/><b>Design</b>"]
        DV5["Test against acceptance criteria<br/><b>PM</b>"]
        DV6["Demo to stakeholders<br/><b>PM + Engineering</b>"]
    end

    subgraph Launch["🚀 LAUNCH"]
        L1["Coordinate launch plan<br/><b>PM</b>"]
        L2["Create marketing materials<br/><b>Design</b>"]
        L3["Deploy to production<br/><b>Engineering</b>"]
        L4["Monitor system performance<br/><b>Engineering</b>"]
        L5["Announce to students<br/><b>PM</b>"]
        L6["Track launch metrics<br/><b>PM</b>"]
    end

    subgraph PostLaunch["📈 POST-LAUNCH"]
        PL1["Analyze product metrics<br/><b>PM</b>"]
        PL2["Gather user feedback<br/><b>PM</b>"]
        PL3["Monitor design metrics<br/><b>Design</b>"]
        PL4["Monitor technical performance<br/><b>Engineering</b>"]
        PL5["Plan iterations<br/><b>PM</b>"]
        PL6["Continuous improvement<br/><b>All Teams</b>"]
    end

    Discovery --> Strategy
    Strategy --> Planning
    Planning --> Design
    Design --> Development
    Development --> Launch
    Launch --> PostLaunch
    PostLaunch -.-> Discovery

    style Discovery fill:#e9d5ff
    style Strategy fill:#dbeafe
    style Planning fill:#cffafe
    style Design fill:#fce7f3
    style Development fill:#dcfce7
    style Launch fill:#fed7aa
    style PostLaunch fill:#fef3c7
```
