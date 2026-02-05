# Requirements Document

## Introduction

The Sentiment-to-Supply (The Bullwhip Breaker) system is a supply chain optimization platform that addresses the Bullwhip Effect in FMCG supply chains. The system shifts from traditional lagging sales data to leading customer sentiment indicators, enabling proactive inventory management and reducing waste through predictive sentiment analysis.

## Glossary

- **Bullwhip_Effect**: Supply chain phenomenon where small changes in consumer demand cause increasingly larger changes in demand up the supply chain
- **Sentiment_Engine**: Component that processes customer reviews and social mentions to generate normalized sentiment scores
- **Simulator**: Component that runs parallel supply chain simulations comparing traditional vs sentiment-adjusted forecasting
- **Dashboard**: Web-based control interface displaying supply chain metrics and projections
- **Sentiment_Score**: Normalized value from 0-100 representing customer sentiment toward a product
- **Base_Sales_Velocity**: Historical average sales rate for a product
- **Seasonality_Factor**: Multiplier accounting for seasonal demand variations
- **Traditional_Forecasting**: Supply chain planning based on historical sales data
- **Sentiment_Adjusted_Forecasting**: Supply chain planning incorporating real-time sentiment analysis

## Requirements

### Requirement 1: Sentiment Analysis Engine

**User Story:** As a supply chain manager, I want to monitor real-time customer sentiment, so that I can anticipate demand changes before they impact sales.

#### Acceptance Criteria

1. WHEN customer reviews are processed, THE Sentiment_Engine SHALL generate a normalized Sentiment_Score between 0 and 100
2. WHEN social media mentions are analyzed, THE Sentiment_Engine SHALL extract sentiment indicators and update the overall score
3. WHEN sentiment data is requested, THE Sentiment_Engine SHALL return the current score within 200ms
4. WHEN invalid review data is provided, THE Sentiment_Engine SHALL reject the input and maintain the current sentiment state
5. THE Sentiment_Engine SHALL process text input and output numerical sentiment values consistently

### Requirement 2: Supply Chain Simulation

**User Story:** As a brand owner, I want to compare traditional forecasting with sentiment-adjusted forecasting, so that I can quantify the benefits of sentiment-driven supply planning.

#### Acceptance Criteria

1. WHEN a simulation is initiated, THE Simulator SHALL run parallel forecasts using both traditional and sentiment-adjusted methods
2. WHEN calculating order quantities, THE Simulator SHALL apply the formula: Week_Order_Quantity = (Base_Sales_Velocity * Seasonality_Factor) * (Sentiment_Score / 100)
3. WHEN sentiment scores change, THE Simulator SHALL immediately recalculate sentiment-adjusted forecasts
4. WHEN traditional forecasting is applied, THE Simulator SHALL use only historical sales data without sentiment adjustment
5. THE Simulator SHALL maintain separate inventory tracking for both forecasting methods
6. WHEN demand shocks occur, THE Simulator SHALL demonstrate the divergence between traditional and sentiment-adjusted approaches

### Requirement 3: Interactive Dashboard Interface

**User Story:** As a supply chain analyst, I want a comprehensive dashboard to visualize supply chain performance, so that I can monitor and control inventory optimization.

#### Acceptance Criteria

1. WHEN the dashboard loads, THE Dashboard SHALL display a dark mode interface with sidebar navigation
2. WHEN displaying the main view, THE Dashboard SHALL show a "Global Status" header with current system metrics
3. WHEN rendering the bullwhip chart, THE Dashboard SHALL display weeks 1-10 with two distinct forecast lines
4. WHEN showing traditional forecasting, THE Dashboard SHALL render a red dashed line representing delayed response patterns
5. WHEN showing sentiment-adjusted forecasting, THE Dashboard SHALL render a green solid line representing proactive adjustments
6. WHEN calculating projected savings, THE Dashboard SHALL display the monetary impact based on forecast differences
7. THE Dashboard SHALL maintain responsive design principles for various screen sizes

### Requirement 4: Real-time Sentiment Feed

**User Story:** As a brand manager, I want to see live customer feedback, so that I can understand what drives sentiment changes.

#### Acceptance Criteria

1. WHEN displaying customer reviews, THE Dashboard SHALL show a scrolling feed of mock reviews for the selected product
2. WHEN sentiment changes occur, THE Dashboard SHALL update the sentiment gauge in real-time
3. WHEN reviews are displayed, THE Dashboard SHALL show review text, timestamp, and individual sentiment indicators
4. THE Dashboard SHALL maintain a dynamic sentiment gauge showing values from 0-100%
5. WHEN new reviews are added, THE Dashboard SHALL automatically scroll and highlight recent additions

### Requirement 5: Demand Shock Simulation

**User Story:** As a supply chain executive, I want to simulate demand disruptions, so that I can demonstrate the value of sentiment-driven forecasting to stakeholders.

#### Acceptance Criteria

1. WHEN the "Simulate Demand Shock" button is clicked, THE Simulator SHALL inject negative sentiment events into the system
2. WHEN demand shock is triggered, THE Simulator SHALL update both forecast lines to show divergent responses
3. WHEN sentiment crashes occur, THE Sentiment_Adjusted_Forecasting SHALL respond immediately while Traditional_Forecasting SHALL maintain delayed response
4. WHEN simulation completes, THE Dashboard SHALL display updated projected savings calculations
5. THE Simulator SHALL demonstrate the "Red Velvet Crash" scenario with sentiment dropping to 30% while sales remain temporarily high

### Requirement 6: Data Visualization and Charts

**User Story:** As a data analyst, I want clear visual representations of supply chain metrics, so that I can quickly identify trends and anomalies.

#### Acceptance Criteria

1. WHEN rendering charts, THE Dashboard SHALL use Recharts library for consistent visualization
2. WHEN displaying time series data, THE Dashboard SHALL show clear axis labels and legends
3. WHEN forecast lines diverge, THE Dashboard SHALL highlight the gap area to emphasize savings potential
4. WHEN hovering over data points, THE Dashboard SHALL display detailed tooltips with exact values
5. THE Dashboard SHALL maintain chart responsiveness and smooth animations during data updates

### Requirement 7: Impact Calculation and Reporting

**User Story:** As a financial controller, I want to quantify the monetary impact of sentiment-driven forecasting, so that I can justify investment in the system.

#### Acceptance Criteria

1. WHEN calculating projected savings, THE Dashboard SHALL compute the difference between traditional and sentiment-adjusted inventory costs
2. WHEN displaying impact metrics, THE Dashboard SHALL show savings in monetary format (e.g., "$1.2M")
3. WHEN simulations run, THE Dashboard SHALL update impact calculations in real-time
4. THE Dashboard SHALL maintain accuracy in financial projections based on inventory waste reduction
5. WHEN presenting results, THE Dashboard SHALL provide clear context for savings calculations

### Requirement 8: System Performance and Responsiveness

**User Story:** As a system user, I want fast and reliable system performance, so that I can make time-sensitive supply chain decisions.

#### Acceptance Criteria

1. WHEN loading the dashboard, THE Dashboard SHALL render within 3 seconds on standard business hardware
2. WHEN processing sentiment updates, THE Sentiment_Engine SHALL complete analysis within 500ms
3. WHEN running simulations, THE Simulator SHALL complete calculations within 1 second for 10-week forecasts
4. WHEN updating visualizations, THE Dashboard SHALL maintain smooth animations at 60fps
5. THE Dashboard SHALL remain responsive during concurrent user interactions and data updates