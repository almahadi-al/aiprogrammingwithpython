# AI Programming with Python - Technical Overview

## Module - 2: Python Functions
**File:** `Module_2_Function.ipynb`

Covers foundational Python function concepts including argument handling with `*args` and `**kwargs`, return type annotations, iterators, and generators. Demonstrates functional programming patterns using lambda functions, map, and apply operations for data transformation pipelines.

## Module - 3: Control Flow
**File:** `Module_3_Control Flow.ipynb`

Explores conditional branching with if-elif-else statements, loop constructs (for/while), nested control structures, and exception handling. Includes practical examples of control flow in data processing and algorithmic problem-solving.

## Module - 5: Object-Oriented Programming
**File:** `oop.ipynb`

Comprehensive OOP coverage including class design principles, single and multiple inheritance hierarchies, polymorphism with method overriding, encapsulation via getters/setters, and abstract base classes (ABCs) for interface enforcement.

## Module - 6: Streamlit Web Applications
**Directory:** `Module - 6/Codes/`

Builds interactive web applications using Streamlit with Gemini AI API integration. Key components include:
- `app.py`: Main application orchestrating note summarization and quiz generation
- `api_calling.py`: Google GenAI client initialization, note summarization prompts, audio transcription via gTTS, and quiz generation logic
- `image.py`, `text.py`, `input.py`: Streamlit UI components for file uploads, text inputs, and control elements
- `video.py`: Video display functionality
- `audio.py`: Audio playback using BytesIO buffers

## Module - 7: Media Processing & API Integration
**Directory:** `Module - 7/Code/`

Implements AI-powered media processing with Gemini API:
- `app.py`: Full-stack Streamlit app for uploading up to 3 images and generating Bangla note summaries with markdown formatting
- `api_calling.py`: Google GenAI client setup (gemini-3-flash-preview model), image-to-text summarization, gTTS audio synthesis in Bengali, and difficulty-aware quiz generation
- `working_image.py`: Standalone image summarization script using PIL for image loading and direct API calls
- `working_with_audio.py`: Audio file handling with gTTS and Streamlit audio player integration

## Module - 8: NumPy Fundamentals
**File:** `numpy-1.ipynb`

Introduces NumPy arrays (ndarray) covering:
- Array creation from lists, tuples, sets, and dictionaries
- Multi-dimensional arrays (1D, 2D, 3D) with shape, dtype, size, and ndim attributes
- Type casting and upcasting behavior
- Array initialization: `zeros`, `ones`, `empty`, `full`, `full_like`
- Random array generation with `rand`, `randint`, `uniform`, `logspace`
- Range-based creation with `arange` and `linspace`
- Linear algebra matrices: `diag`, `eye`
- Indexing, slicing, and boolean masking
- Advanced indexing with fancy indexing and array splitting (`array_split`, `split`)

## Module - 9: NumPy Advanced Operations
**File:** `numpy2.ipynb`

Builds on NumPy fundamentals with:
- Array reshaping and flattening operations
- Concatenation along axes with `concatenate`
- Matrix transpose and array manipulation
- Element-wise arithmetic and mathematical functions (trigonometry, logarithms, square roots)
- Cumulative operations (`cumulative_sum`)
- Logical comparisons and reduction functions (`all`, `any`)
- Sorting strategies: in-place vs. copy-based, axis-specific sorting
- Searching with `argmax`, `argmin`, `where`
- Statistical analysis: unique values with counts, statistics via `genfromtxt`
- Linear algebra: dot products, matrix rank, determinant calculation

## Module - 10: Pandas Data Manipulation
**File:** `pandas.ipynb`

Covers core pandas DataFrame operations:
- Data loading from CSV files with headers
- Data inspection: `head`, `tail`, `info`, `describe`
- Selection techniques: `.loc` (label-based), `.iloc` (position-based), `.query`
- Filtering with boolean masks and string pattern matching
- Handling missing data: `isna`, `dropna`, `fillna`
- Column operations: adding, renaming, deleting
- GroupBy operations for aggregation and transformation
- Merging and joining multiple DataFrames
- Data type conversion and validation

## Module - 12: Advanced Pandas Operations
**File:** `pandas_2.ipynb`

Advanced pandas techniques including:
- Regex-based string filtering with `str.contains`, anchors (^, $), and case-insensitive matching
- Multi-condition boolean indexing with OR/AND operators
- Dynamic column creation: constant values and computed formulas (handling NaN propagation)
- Row and column-wise operations using vectorized expressions
- Data cleaning pipelines for real-world datasets

## Module - 13: Data Visualization
**File:** `Data Visualization.ipynb`

Fundamental visualization with matplotlib:
- 2D line plots for time-series and functional relationships
- Scatter plots for bivariate analysis
- Bar charts for categorical comparisons
- Histograms and density plots for distribution analysis
- Subplots and figure management for multi-plot layouts
- Customization of labels, legends, gridlines, and aesthetics

## Module - 14: Advanced Visualization
**File:** `Visualization with Seaborn and Plotly.ipynb`

Modern visualization libraries:
- **Seaborn:** Statistical plots (heatmap, pairplot, violin, box plots), palette customization, and regression visualizations
- **Plotly:** Interactive plots with zoom/pan capabilities, 3D visualizations, and web-ready output
- Multi-library integration for comparative analysis
- Styling best practices and publication-quality graphics

---

*Generated: December 10, 2026*
