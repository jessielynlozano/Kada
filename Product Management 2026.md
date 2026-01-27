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
import React from 'react';

const ProductLifecycleChart = () => {
  const phases = [
    {
      name: 'Discovery',
      steps: ['Identify problem', 'Market research', 'Define metrics'],
      pm: 'Lead research & validation',
      design: 'User research support',
      eng: 'Technical feasibility'
    },
    {
      name: 'Strategy',
      steps: ['Product vision', 'Prioritize opportunities', 'Business case'],
      pm: 'Define vision & roadmap',
      design: 'Design complexity assessment',
      eng: 'Effort estimation'
    },
    {
      name: 'Planning',
      steps: ['Write PRD', 'Design exploration', 'Technical planning', 'Sprint planning'],
      pm: 'Create PRD & plan sprints',
      design: 'Wireframes & user flows',
      eng: 'System architecture'
    },
    {
      name: 'Design',
      steps: ['User flows', 'Wireframing', 'Prototyping', 'High-fidelity design'],
      pm: 'Review & validate',
      design: 'Create all design assets',
      eng: 'Review for feasibility'
    },
    {
      name: 'Development',
      steps: ['Sprint execution', 'QA', 'Integration testing', 'Demos'],
      pm: 'Facilitate & remove blockers',
      design: 'Design QA',
      eng: 'Build & test features'
    },
    {
      name: 'Launch',
      steps: ['Pre-launch prep', 'Deployment', 'Communications', 'Monitor'],
      pm: 'Coordinate launch',
      design: 'Marketing materials',
      eng: 'Deploy & monitor'
    },
    {
      name: 'Post-Launch',
      steps: ['Performance analysis', 'User feedback', 'Iteration planning'],
      pm: 'Analyze & prioritize',
      design: 'Design iterations',
      eng: 'Optimize & refactor'
    },
    {
      name: 'Sunset',
      steps: ['Deprecation planning', 'User communication', 'Decommissioning'],
      pm: 'Plan & communicate',
      design: 'Migration UX',
      eng: 'Remove & archive'
    }
  ];

  return (
    <div className="w-full max-w-6xl mx-auto p-6 bg-white">
      <div className="mb-8">
        <h1 className="text-2xl font-bold text-gray-900 mb-1">Product Lifecycle</h1>
        <p className="text-sm text-gray-600">KadaKareer Product Development Framework</p>
      </div>

      <div className="space-y-6">
        {phases.map((phase, index) => (
          <div key={index} className="border border-gray-200 rounded p-4">
            <div className="flex items-start gap-4">
              <div className="flex-shrink-0 w-8 h-8 bg-gray-900 text-white rounded flex items-center justify-center font-bold text-sm">
                {index + 1}
              </div>
              
              <div className="flex-1">
                <h2 className="text-lg font-bold text-gray-900 mb-3">{phase.name}</h2>
                
                <div className="mb-3">
                  <p className="text-xs font-semibold text-gray-500 uppercase mb-1">Steps</p>
                  <p className="text-sm text-gray-700">{phase.steps.join(' • ')}</p>
                </div>

                <div className="grid grid-cols-3 gap-3 text-sm">
                  <div>
                    <p className="font-semibold text-gray-900 mb-1">PM</p>
                    <p className="text-gray-600">{phase.pm}</p>
                  </div>
                  <div>
                    <p className="font-semibold text-gray-900 mb-1">Design</p>
                    <p className="text-gray-600">{phase.design}</p>
                  </div>
                  <div>
                    <p className="font-semibold text-gray-900 mb-1">Engineering</p>
                    <p className="text-gray-600">{phase.eng}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default ProductLifecycleChart;
```
