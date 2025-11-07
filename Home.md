# Welcome to the Bookmarketing.AI Wiki!

This wiki provides comprehensive documentation for the Bookmarketing.AI platform. Whether you are a developer, a contributor, or a user, you will find valuable information about the project's architecture, features, and setup process.

## Our Mission

At Bookmarketing.AI, our mission is to empower authors by providing them with a suite of AI-driven tools that simplify the complexities of book marketing. We believe that every author deserves to have their story heard, and our platform is designed to connect their work with a global audience of one million readers and beyond.

## How to Navigate This Wiki

Use the sidebar to navigate through the different sections of this wiki. You will find detailed information on the following topics:

-   **Getting Started:** Step-by-step instructions for setting up your local development environment.
-   **Key Features:** A comprehensive overview of the AI-powered marketing capabilities offered by the platform.
-   **Technology Stack:** A detailed list of the technologies used to build Bookmarketing.AI.
-   **Project Structure:** A visual representation and explanation of the project's architecture.

We are constantly working to improve our platform and documentation. If you have any questions or suggestions, please feel free to contribute to the project or open an issue on our [GitHub repository](https://github.com/leonidas-esquire/Bookmarketing.AI).


## Directory Structure

```
Bookmarketing.AI/
├── README.md                                    # Comprehensive project overview
├── package.json                                 # Project dependencies and scripts
├── tsconfig.json                                # TypeScript configuration
├── vite.config.ts                               # Vite build configuration
├── index.html                                   # Application entry point
├── index.tsx                                    # React application bootstrap
├── App.tsx                                      # Main application component
├── types.ts                                     # TypeScript type definitions
├── metadata.json                                # Project metadata
├── Bookmarketing_ai.png                         # Project cover image
├── project-structure.mmd                        # Mermaid diagram source
├── project-structure.png                        # Project structure visualization
│
├── components/                                  # React components
│   ├── Dashboard.tsx                            # Main dashboard component
│   ├── Header.tsx                               # Application header
│   ├── LeftSidebar.tsx                          # Navigation sidebar
│   ├── LoginScreen.tsx                          # User authentication
│   │
│   ├── BookDNAAnalyzer.tsx                      # Book analysis tool
│   ├── CampaignArchitectureGenerator.tsx        # Campaign planning
│   ├── MultiChannelStrategyGenerator.tsx        # Multi-channel marketing
│   ├── AssetGenerator.tsx                       # Marketing asset creation
│   │
│   ├── MarketingVideoCreator.tsx                # Video campaign creator
│   ├── ImageEditor.tsx                          # Cover art editor
│   ├── AudiobookSampleCreator.tsx               # Audio content generator
│   ├── VideoGenerator.tsx                       # Video generation tool
│   │
│   ├── MarketResearch.tsx                       # Market intelligence
│   ├── ContentAnalyzer.tsx                      # Content analysis
│   ├── FunnelBuilder.tsx                        # Sales funnel builder
│   ├── DirectSalesChannel.tsx                   # Direct sales platform
│   ├── SalesAnalytics.tsx                       # Sales analytics dashboard
│   │
│   ├── WebsiteBuilder.tsx                       # Author website builder
│   ├── BookDistributor.tsx                      # Book distribution tool
│   ├── AudioTranscriber.tsx                     # Audio transcription
│   │
│   ├── AddBookModal.tsx                         # Book addition modal
│   ├── ConfirmationModal.tsx                    # Confirmation dialogs
│   ├── StripeCheckoutModal.tsx                  # Payment checkout
│   ├── FileUploader.tsx                         # File upload component
│   ├── LoadingSpinner.tsx                       # Loading indicator
│   ├── ToolCard.tsx                             # Tool display card
│   ├── StatCard.tsx                             # Statistics card
│   ├── SalesChart.tsx                           # Sales chart component
│   ├── SalesSidebar.tsx                         # Sales sidebar
│   ├── PublicSalesPage.tsx                      # Public sales page
│   ├── AnalysisDisplay.tsx                      # Analysis results display
│   ├── AudienceAnalyzer.tsx                     # Audience analysis
│   ├── AudienceProfileDisplay.tsx               # Audience profile view
│   ├── FunnelDisplay.tsx                        # Funnel visualization
│   ├── VideoPlanDisplay.tsx                     # Video plan display
│   ├── GeneratorModule.tsx                      # Content generator module
│   ├── ImageGenerator.tsx                       # Image generation
│   ├── MarketingChatbot.tsx                     # Marketing chatbot
│   └── MarketingCopywriter.tsx                  # Copywriting assistant
│
└── services/                                    # Business logic services
    ├── geminiService.ts                         # Google Gemini API integration
    ├── pdfExportService.ts                      # PDF export functionality
    └── salesDataService.ts                      # Sales data management
```
