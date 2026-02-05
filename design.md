# Design Document: Sentiment-to-Supply (The Bullwhip Breaker)

## Overview

The Sentiment-to-Supply system is a real-time supply chain optimization platform that leverages customer sentiment analysis to predict demand changes before they manifest in sales data. The system addresses the Bullwhip Effect by shifting from reactive sales-based forecasting to proactive sentiment-driven planning.

The platform consists of three core components: The Listener (sentiment analysis engine), The Simulator (parallel forecasting engine), and The Dashboard (visualization and control interface). The system demonstrates its value through a compelling "Red Velvet Crash" scenario where sentiment-adjusted forecasting prevents massive inventory waste that traditional methods cannot avoid.

Key research findings indicate that [real-time sentiment analysis can provide immediate insights for decision-makers](https://aws.amazon.com/blogs/machine-learning/real-time-analysis-of-customer-sentiment-using-aws/), enabling companies to react quickly to customer sentiment changes rather than waiting for batch processing results. Modern RAG architectures support [processing over 1 million articles daily](https://www.zenml.io/llmops-database/production-scale-rag-system-for-real-time-news-processing-and-analysis) with microservices patterns, providing the scalability needed for enterprise FMCG applications.

## Architecture

### System Architecture

The system follows a modern web application architecture with clear separation between frontend presentation, business logic, and data processing layers:

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[Next.js Dashboard]
        Charts[Recharts Visualization]
    end
    
    subgraph "Business Logic Layer"
        Simulator[Simulation Engine]
        SentimentEngine[Sentiment Analysis Engine]
        RAG[RAG Review Processor]
    end
    
    subgraph "Data Layer"
        ReviewData[Mock Review Data]
        SentimentScores[Sentiment Scores]
        ForecastData[Forecast Results]
    end
    
    UI --> Simulator
    UI --> SentimentEngine
    Charts --> ForecastData
    Simulator --> ForecastData
    SentimentEngine --> SentimentScores
    RAG --> SentimentEngine
    ReviewData --> RAG
```

### Technology Stack

**Frontend**: Next.js with React provides server-side rendering capabilities and optimal performance for enterprise dashboards. [Next.js integrates seamlessly with Recharts](https://ably.com/blog/informational-dashboard-with-nextjs-and-recharts) for data visualization, though client-side rendering is required for chart components.

**Styling**: Tailwind CSS enables rapid development of the dark mode enterprise interface with consistent design system principles.

**Visualization**: Recharts offers [customizable chart components specifically built for React](https://www.codesnaps.io/blog/react-charts-with-recharts), providing the line charts needed for bullwhip effect visualization.

**Logic Layer**: The simulation engine can be implemented in either Python or Node.js, with Node.js providing better integration with the Next.js frontend for real-time updates.

**AI Integration**: RAG (Retrieval-Augmented Generation) processes customer reviews and social mentions to extract sentiment indicators, leveraging modern NLP techniques for accurate sentiment scoring.

## Components and Interfaces

### The Listener (Sentiment Engine)

**Purpose**: Processes customer reviews and social media mentions to generate normalized sentiment scores.

**Core Interface**:
```typescript
interface SentimentEngine {
  processReview(reviewText: string, timestamp: Date): SentimentResult
  getCurrentScore(): number // 0-100
  updateSentimentFeed(): ReviewFeedItem[]
  injectDemandShock(): void // For simulation
}

interface SentimentResult {
  score: number // 0-100
  confidence: number
  keywords: string[]
  timestamp: Date
}

interface ReviewFeedItem {
  id: string
  text: string
  sentiment: number
  timestamp: Date
  product: string
}
```

**Key Responsibilities**:
- Text preprocessing and normalization
- Sentiment classification using NLP models
- Score aggregation and weighting
- Real-time feed management
- Demand shock simulation injection

### The Simulator (Agent Logic)

**Purpose**: Runs parallel supply chain simulations comparing traditional vs sentiment-adjusted forecasting.

**Core Interface**:
```typescript
interface Simulator {
  runSimulation(weeks: number): SimulationResult
  calculateOrderQuantity(method: ForecastMethod, week: number): number
  getCurrentForecasts(): ForecastData
  triggerDemandShock(): void
}

interface SimulationResult {
  traditionalForecast: WeeklyData[]
  sentimentAdjustedForecast: WeeklyData[]
  projectedSavings: number
  inventoryWaste: InventoryMetrics
}

interface WeeklyData {
  week: number
  orderQuantity: number
  actualDemand: number
  inventoryLevel: number
  wasteAmount: number
}

enum ForecastMethod {
  TRADITIONAL = 'traditional',
  SENTIMENT_ADJUSTED = 'sentiment_adjusted'
}
```

**Core Algorithm Implementation**:
```
Week_Order_Quantity = (Base_Sales_Velocity * Seasonality_Factor) * (Sentiment_Score / 100)

Where:
- Base_Sales_Velocity: Historical average (e.g., 1000 units/week)
- Seasonality_Factor: Seasonal multiplier (0.8 - 1.2)
- Sentiment_Score: Current sentiment (0-100)
```

**Key Responsibilities**:
- Parallel forecast execution
- Order quantity calculations
- Inventory tracking for both methods
- Savings calculation
- Demand shock scenario management

### The Dashboard (Control Tower)

**Purpose**: Provides comprehensive visualization and control interface for supply chain monitoring.

**Core Interface**:
```typescript
interface Dashboard {
  renderBullwhipChart(): ChartComponent
  updateSentimentGauge(score: number): void
  displayImpactCard(savings: number): void
  handleDemandShockSimulation(): void
}

interface ChartComponent {
  data: ChartDataPoint[]
  config: ChartConfiguration
  animations: AnimationSettings
}

interface ChartDataPoint {
  week: number
  traditional: number
  sentimentAdjusted: number
  actualDemand?: number
}
```

**Key Responsibilities**:
- Real-time data visualization
- User interaction handling
- Responsive layout management
- Dark mode theme consistency
- Animation and transition management

## Data Models

### Sentiment Data Model

```typescript
interface SentimentData {
  productId: string
  currentScore: number // 0-100
  historicalScores: TimestampedScore[]
  reviewCount: number
  lastUpdated: Date
  trendDirection: 'up' | 'down' | 'stable'
}

interface TimestampedScore {
  timestamp: Date
  score: number
  reviewId?: string
}
```

### Forecast Data Model

```typescript
interface ForecastData {
  productId: string
  scenario: string // e.g., "Red Velvet Crash"
  weeks: WeeklyForecast[]
  metadata: ForecastMetadata
}

interface WeeklyForecast {
  week: number
  traditional: ForecastPoint
  sentimentAdjusted: ForecastPoint
  actualDemand?: number
  sentimentScore: number
}

interface ForecastPoint {
  orderQuantity: number
  inventoryLevel: number
  cost: number
  waste: number
}

interface ForecastMetadata {
  baseSalesVelocity: number
  seasonalityFactor: number
  simulationStartDate: Date
  lastUpdated: Date
}
```

### Review Data Model

```typescript
interface ReviewData {
  id: string
  productName: string
  reviewText: string
  timestamp: Date
  sentiment: SentimentAnalysis
  source: 'social' | 'review' | 'survey'
  impact: 'high' | 'medium' | 'low'
}

interface SentimentAnalysis {
  score: number // 0-100
  polarity: 'positive' | 'negative' | 'neutral'
  confidence: number
  keywords: string[]
  emotions: EmotionScores
}

interface EmotionScores {
  joy: number
  anger: number
  fear: number
  sadness: number
  surprise: number
}
```

### Simulation Configuration Model

```typescript
interface SimulationConfig {
  scenarioName: string
  duration: number // weeks
  baseSalesVelocity: number
  seasonalityPattern: number[]
  demandShockTiming: number // week number
  sentimentCrashValue: number // target sentiment score
  recoveryPattern: 'linear' | 'exponential' | 'step'
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Sentiment Score Normalization
*For any* customer review or social media mention, when processed by the Sentiment_Engine, the output score should be between 0 and 100 inclusive, and identical inputs should produce identical scores
**Validates: Requirements 1.1, 1.2, 1.5**

### Property 2: Sentiment Engine Performance
*For any* sentiment data request, the Sentiment_Engine should return the current score within 200ms
**Validates: Requirements 1.3**

### Property 3: Invalid Input Rejection
*For any* invalid review data input, the Sentiment_Engine should reject the input and maintain the current sentiment state unchanged
**Validates: Requirements 1.4**

### Property 4: Parallel Forecast Execution
*For any* simulation initiation, the Simulator should generate both traditional and sentiment-adjusted forecasts with equal length data arrays
**Validates: Requirements 2.1**

### Property 5: Order Quantity Formula Compliance
*For any* combination of base sales velocity, seasonality factor, and sentiment score, the calculated order quantity should equal (Base_Sales_Velocity * Seasonality_Factor) * (Sentiment_Score / 100)
**Validates: Requirements 2.2**

### Property 6: Sentiment-Adjusted Forecast Reactivity
*For any* sentiment score change, the sentiment-adjusted forecast should update immediately while the traditional forecast should remain unchanged
**Validates: Requirements 2.3, 2.4**

### Property 7: Independent Inventory Tracking
*For any* inventory changes in one forecasting method, the inventory levels in the other method should remain unaffected
**Validates: Requirements 2.5**

### Property 8: Demand Shock Divergence
*For any* demand shock event, the traditional and sentiment-adjusted forecast lines should diverge, with sentiment-adjusted responding immediately and traditional showing delayed response
**Validates: Requirements 2.6, 5.2, 5.3**

### Property 9: Chart Rendering Requirements
*For any* bullwhip chart rendering, the chart should display exactly 10 weeks of data with two distinct forecast lines (red dashed for traditional, green solid for sentiment-adjusted)
**Validates: Requirements 3.3, 3.4, 3.5**

### Property 10: Responsive Design Compliance
*For any* screen size between 320px and 2560px width, the dashboard should maintain functional layout and readability
**Validates: Requirements 3.7**

### Property 11: Review Feed Display Completeness
*For any* displayed customer review, the interface should show review text, timestamp, and individual sentiment indicators
**Validates: Requirements 4.1, 4.3**

### Property 12: Real-time UI Updates
*For any* sentiment score change or simulation progress, the dashboard should update the sentiment gauge and impact calculations immediately
**Validates: Requirements 4.2, 7.3**

### Property 13: Sentiment Gauge Range Compliance
*For any* sentiment gauge display, the shown value should be between 0-100% and accurately reflect the current sentiment score
**Validates: Requirements 4.4**

### Property 14: Demand Shock Button Functionality
*For any* "Simulate Demand Shock" button click, the system should inject negative sentiment events and update both forecast lines to show divergent responses
**Validates: Requirements 5.1, 5.2**

### Property 15: Chart Labeling and Interactivity
*For any* time series chart display, the chart should include clear axis labels, legends, and display detailed tooltips with exact values when hovering over data points
**Validates: Requirements 6.2, 6.4**

### Property 16: Savings Calculation Accuracy
*For any* simulation run, the projected savings should be calculated as the difference between traditional and sentiment-adjusted inventory costs, displayed in monetary format, and include clear explanatory context
**Validates: Requirements 7.1, 7.2, 7.4, 7.5**

### Property 17: System Performance Requirements
*For any* dashboard load, sentiment processing, or 10-week simulation, the operations should complete within their specified time limits (3s, 500ms, 1s respectively)
**Validates: Requirements 8.1, 8.2, 8.3**

### Property 18: Concurrent Operation Responsiveness
*For any* concurrent user interactions during data updates, the dashboard should remain responsive and handle all interactions appropriately
**Validates: Requirements 8.5**

## Error Handling

### Sentiment Engine Error Handling

**Invalid Input Processing**: The sentiment engine must gracefully handle malformed review text, empty inputs, and non-text data types. Invalid inputs should be logged but not crash the system, maintaining the current sentiment state.

**API Timeout Handling**: When external sentiment analysis services are unavailable, the system should fall back to cached sentiment scores or default neutral values (50) to maintain operational continuity.

**Score Boundary Enforcement**: All sentiment scores must be clamped to the 0-100 range. Scores outside this range should be automatically adjusted to the nearest boundary value.

### Simulation Engine Error Handling

**Division by Zero Protection**: When sentiment scores reach zero, the order quantity calculation should handle division gracefully, potentially using a minimum threshold (e.g., 1) to prevent zero-division errors.

**Negative Value Handling**: All calculated values (order quantities, inventory levels) must be non-negative. Negative calculations should be clamped to zero with appropriate logging.

**Data Consistency Validation**: Before running simulations, the system should validate that all required parameters (base sales velocity, seasonality factors) are present and within reasonable ranges.

### Dashboard Error Handling

**Chart Rendering Failures**: If chart data is malformed or missing, the dashboard should display placeholder charts with error messages rather than crashing the interface.

**Real-time Update Failures**: When real-time updates fail, the dashboard should gracefully degrade to manual refresh mode and notify users of the connectivity issue.

**Performance Degradation**: If performance requirements cannot be met due to system load, the dashboard should prioritize core functionality over animations and visual enhancements.

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points between components. Unit tests should verify concrete scenarios like the "Red Velvet Crash" simulation and specific UI interactions.

**Property Tests**: Verify universal properties across all inputs using randomized test data. Property tests should validate mathematical formulas, data transformations, and system invariants across thousands of generated inputs.

### Property-Based Testing Configuration

**Testing Library**: Use `fast-check` for JavaScript/TypeScript property-based testing, configured for minimum 100 iterations per property test to ensure comprehensive input coverage.

**Test Tagging**: Each property test must reference its corresponding design document property using the format:
`// Feature: sentiment-to-supply, Property N: [property description]`

**Coverage Requirements**: 
- All 18 correctness properties must be implemented as property-based tests
- Each property test should generate diverse input scenarios
- Tests should validate both positive and negative cases
- Performance properties should include load testing scenarios

### Unit Testing Focus Areas

**Specific Scenarios**: 
- Red Velvet Crash simulation with exact sentiment and sales patterns
- Dashboard loading and initial state verification
- Button click interactions and their immediate effects

**Integration Testing**:
- End-to-end simulation workflows
- Real-time data flow between components
- Chart rendering with various data configurations

**Edge Case Testing**:
- Boundary value testing for sentiment scores (0, 100)
- Empty data scenarios
- Network failure simulation
- Concurrent user interaction scenarios

### Testing Implementation Requirements

Each correctness property must be implemented by a single property-based test that:
1. Generates appropriate random inputs for the property domain
2. Executes the system behavior being tested
3. Validates the expected property holds true
4. Includes the required feature and property tag comment
5. Runs for minimum 100 iterations to ensure statistical confidence

The testing strategy ensures that both concrete examples work correctly (unit tests) and universal properties hold across all possible inputs (property tests), providing comprehensive validation of system correctness.