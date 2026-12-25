# Awesome Python Overview

The definitive list that answers "I want to do X in Python, which tool should I use?"

[🏠 Home](/README.md) · [🔥 Feed](https://www.trackawesomelist.com/vinta/awesome-python/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 vinta/awesome-python](https://github.com/vinta/awesome-python) · ⭐ 342K · 🏷️ Programming Languages

[ [Daily](/content/vinta/awesome-python/README.md) / [Weekly](/content/vinta/awesome-python/week/README.md) / Overview ]

---

# [Awesome Python](https://awesome-python.com/)

An opinionated guide to the best Python frameworks, libraries, and tools.

**Visit the [website](https://awesome-python.com/?utm_source=github.com\&utm_medium=referral\&utm_campaign=project_search\&utm_content=readme#library-index) to search and filter projects more easily.**

## **Sponsors**

*   [iPulse AI](https://ipulseai.com?utm_source=awesome-python\&utm_medium=sponsorship\&utm_campaign=sponsor\&utm_content=readme) - Open Agentic Investment Research Platform. Inspect deep multi-agent market forecasts and stock picks.

> Sponsor slots open, from $99/month. The **#10 most-starred repo on GitHub**. Put your product in front of Python developers. [Become a sponsor](https://awesome-python.com/sponsorship/?utm_source=github.com\&utm_medium=referral\&utm_campaign=sponsorship\&utm_content=readme).

## Categories

**AI & ML**

*   [AI and Agents](#ai-and-agents)
*   [Deep Learning](#deep-learning)
*   [Machine Learning](#machine-learning)
*   [Natural Language Processing](#natural-language-processing)
*   [Computer Vision](#computer-vision)
*   [Recommender Systems](#recommender-systems)

**Web Development**

*   [Web Frameworks](#web-frameworks)
*   [Web APIs](#web-apis)
*   [Web Servers](#web-servers)
*   [WebSocket](#websocket)
*   [Template Engines](#template-engines)
*   [Web Asset Management](#web-asset-management)
*   [Authentication](#authentication)
*   [Admin Panels](#admin-panels)
*   [CMS](#cms)
*   [ERP](#erp)
*   [Static Site Generators](#static-site-generators)

**HTTP & Scraping**

*   [HTTP Clients](#http-clients)
*   [Web Scraping](#web-scraping)
*   [Email](#email)

**Database & Storage**

*   [ORM](#orm)
*   [Database Drivers](#database-drivers)
*   [Database](#database)
*   [Caching](#caching)
*   [Search](#search)
*   [Serialization](#serialization)

**Data & Science**

*   [Data Analysis](#data-analysis)
*   [Data Ingestion / ETL](#data-ingestion--etl)
*   [Data Validation](#data-validation)
*   [Data Visualization](#data-visualization)
*   [Geolocation](#geolocation)
*   [Science](#science)
*   [Quantum Computing](#quantum-computing)

**Developer Tools**

*   [Algorithms and Design Patterns](#algorithms-and-design-patterns)
*   [Interactive Interpreter](#interactive-interpreter)
*   [Code Analysis](#code-analysis)
*   [Testing](#testing)
*   [Mocking and Test Data](#mocking-and-test-data)
*   [Debugging Tools](#debugging-tools)
*   [Build Tools](#build-tools)
*   [Documentation](#documentation)

**DevOps**

*   [DevOps Tools](#devops-tools)
*   [Distributed Computing](#distributed-computing)
*   [Task Queues](#task-queues)
*   [Messaging](#messaging)
*   [Job Schedulers](#job-schedulers)
*   [Logging](#logging)
*   [Network Virtualization](#network-virtualization)

**CLI & GUI**

*   [CLI Development](#cli-development)
*   [CLI Tools](#cli-tools)
*   [GUI Development](#gui-development)

**Text & Documents**

*   [Text Processing](#text-processing)
*   [HTML Manipulation](#html-manipulation)
*   [File Format Processing](#file-format-processing)
*   [File Manipulation](#file-manipulation)

**Media**

*   [Image Processing](#image-processing)
*   [Audio & Video Processing](#audio--video-processing)
*   [Game Development](#game-development)

**Python Language**

*   [Implementations](#implementations)
*   [C and C++ Bindings](#c-and-c-bindings)
*   [Built-in Classes Enhancement](#built-in-classes-enhancement)
*   [Functional Programming](#functional-programming)
*   [Asynchronous Programming](#asynchronous-programming)
*   [Date and Time](#date-and-time)

**Python Toolchain**

*   [Environment Management](#environment-management)
*   [Package Management](#package-management)
*   [Package Repositories](#package-repositories)
*   [Distribution](#distribution)
*   [Configuration Files](#configuration-files)

**Security**

*   [Cryptography](#cryptography)
*   [Penetration Testing](#penetration-testing)
*   [Supply Chain Security](#supply-chain-security)
*   [Web Security](#web-security)

**Other**

*   [Hardware](#hardware)
*   [Microsoft Windows](#microsoft-windows)
*   [Miscellaneous](#miscellaneous)

## Projects

**AI & ML**

### AI and Agents

*Libraries for building AI applications, LLM integrations, and autonomous agents.*

*   Agent Skills
    *   [django-ai-plugins (⭐189)](https://github.com/vintasoftware/django-ai-plugins) - Django backend agent skills for Django, DRF, Celery, and Django-specific code review.
    *   [scientific-agent-skills (⭐61k)](https://github.com/K-Dense-AI/scientific-agent-skills) - Agent skills for scientific research and analysis with Python libraries like scikit-learn, polars, and biopython.
    *   [sentry-skills (⭐1.3k)](https://github.com/getsentry/skills) - Agent skills the Sentry team uses for code review, pull requests, and Django reviews.
    *   [trailofbits-skills (⭐9.1k)](https://github.com/trailofbits/skills) - Security skills for vulnerability detection, auditing, and testing.
    *   [hal-9000 (⭐145)](https://github.com/vinta/hal-9000) - Agent skills, plugins, and Claude Code/Codex setup sharpened by daily use.
*   Orchestration
    *   [langchain (⭐151k)](https://github.com/langchain-ai/langchain) - A framework for building agents and LLM-powered applications.
    *   [langgraph (⭐47k)](https://github.com/langchain-ai/langgraph) - Low-level orchestration framework for building stateful, long-running LLM agents.
    *   [pydantic-ai (⭐22k)](https://github.com/pydantic/pydantic-ai) - A Python agent framework for building generative AI applications with structured schemas.
    *   [crewai (⭐62k)](https://github.com/crewAIInc/crewAI) - A framework for orchestrating role-playing autonomous AI agents for collaborative task solving.
*   Vendor Agent SDKs
    *   [claude-agent-sdk (⭐8.9k)](https://github.com/anthropics/claude-agent-sdk-python) - Anthropic's Python SDK for building AI agents on Claude Code's harness — custom tools, in-process MCP servers, hooks.
    *   [openai-agents (⭐32k)](https://github.com/openai/openai-agents-python) - OpenAI's framework for building and managing AI agents.
    *   [google-adk (⭐23k)](https://github.com/google/adk-python) - Google's code-first toolkit for building, evaluating, and deploying AI agents.
*   Model Context Protocol
    *   [mcp (⭐25k)](https://github.com/modelcontextprotocol/python-sdk) - The official Python SDK for building Model Context Protocol servers and clients.
    *   [fastmcp (⭐29k)](https://github.com/PrefectHQ/fastmcp) - A high-level, Pythonic framework for building MCP servers and clients.
*   Code Sandboxes
    *   [pydantic-monty (⭐9.4k)](https://github.com/pydantic/monty) - A secure Python sandbox written in Rust for running AI-written code.
*   Personal Assistants
    *   [hermes-agent (⭐274k)](https://github.com/NousResearch/hermes-agent) - An adaptive personal AI assistant that grows with you.
    *   [AstrBot (⭐49k)](https://github.com/AstrBotDevs/AstrBot) - A multi-platform AI assistant that connects LLMs to chat apps like Telegram, Slack, and QQ, extensible with Python plugins.
*   Prompt Optimization
    *   [dspy (⭐40k)](https://github.com/stanfordnlp/dspy) - A framework for programming, not prompting, language models.
*   Data Layer
    *   [instructor (⭐14k)](https://github.com/567-labs/instructor) - A library for extracting structured data from LLMs, powered by Pydantic.
    *   [llama-index (⭐53k)](https://github.com/run-llama/llama_index) - A toolkit for building RAG pipelines and agents over your data.
    *   [mem0 (⭐71k)](https://github.com/mem0ai/mem0) - An intelligent memory layer for AI agents enabling personalized interactions.
    *   [openviking (⭐44k)](https://github.com/volcengine/OpenViking) - A context database for AI agents that unifies memory, resources, and skills.
    *   [semantica (⭐15k)](https://github.com/semantica-agi/semantica) - A graph-native context and knowledge layer for AI agents with reasoning, provenance, and governance.
*   Pre-trained Models
    *   [transformers (⭐170k)](https://github.com/huggingface/transformers) - The model-definition framework for pretrained models in text, computer vision, audio, video, and multimodal tasks, for inference and training.
    *   [sentence-transformers (⭐19k)](https://github.com/huggingface/sentence-transformers) - Compute embeddings, run retrieval, and rerank results with pretrained and fine-tuned models.
*   Local LLM Inference
    *   [ollama (⭐11k)](https://github.com/ollama/ollama-python) - Python client for Ollama, which downloads and runs open-weight LLMs locally.
    *   [llama-cpp-python (⭐11k)](https://github.com/abetlen/llama-cpp-python) - Python bindings for llama.cpp, for running GGUF models locally.
    *   [mlx-lm (⭐8.1k)](https://github.com/ml-explore/mlx-lm) - Run and fine-tune large language models on Apple Silicon with MLX.
*   LLM Serving
    *   [vllm (⭐100k)](https://github.com/vllm-project/vllm) - A high-throughput and memory-efficient inference and serving engine for LLMs.
    *   [sglang (⭐40k)](https://github.com/sgl-project/sglang) - A high-performance serving framework for large language models and multimodal models.
    *   [deepinfer (⭐28k)](https://github.com/deepseek-ai/DeepInfer) - DeepSeek's production inference engine for DeepSeek models, with MoE expert parallelism.
*   Image and Video Generation
    *   [diffusers (⭐35k)](https://github.com/huggingface/diffusers) - Pre-trained diffusion models for generating and editing images, audio, and video.
*   Fine-tuning
    *   [peft (⭐22k)](https://github.com/huggingface/peft) - A library for parameter-efficient fine-tuning of large pretrained models.
    *   [trl (⭐20k)](https://github.com/huggingface/trl) - A library for post-training transformer language models with SFT, DPO, GRPO, and other trainers.
    *   [unsloth (⭐85k)](https://github.com/unslothai/unsloth) - Faster, lower-memory LLM fine-tuning, as a Python library or a desktop app.
    *   [axolotl (⭐13k)](https://github.com/axolotl-ai-cloud/axolotl) - A framework for fine-tuning and post-training large language models.
*   Speech
    *   [faster-whisper (⭐28k)](https://github.com/SYSTRAN/faster-whisper) - A Whisper reimplementation on CTranslate2, up to 4 times faster than openai-whisper with less memory.
    *   [openai-whisper (⭐115k)](https://github.com/openai/whisper) - A general-purpose automatic speech recognition model trained on 680k hours of multilingual and multitask supervised data.
    *   [gTTS (⭐2.6k)](https://github.com/pndurette/gTTS) - Python library and CLI tool for converting text to speech using Google Translate TTS.
    *   [mlx-audio (⭐8.5k)](https://github.com/Neywa-Labs/mlx-audio) - Run text-to-speech and speech-to-text models locally on Apple Silicon with MLX.
    *   [funasr (⭐21k)](https://github.com/modelscope/FunASR) - Industrial-grade speech recognition toolkit with speaker diarization and emotion detection.

### Deep Learning

*Frameworks for neural networks and deep learning. Also see [awesome-deep-learning (⭐29k)](https://github.com/ChristosChristofidis/awesome-deep-learning).*

*   Frameworks
    *   [pytorch (⭐106k)](https://github.com/pytorch/pytorch) - Tensors and dynamic neural networks in Python with strong GPU acceleration.
    *   [pytorch-lightning (⭐32k)](https://github.com/Lightning-AI/pytorch-lightning) - Deep learning framework to train, deploy, and ship AI products Lightning fast.
    *   [jax (⭐37k)](https://github.com/jax-ml/jax) - A library for high-performance numerical computing with autodiff and JIT compilation.
    *   [keras (⭐64k)](https://github.com/keras-team/keras) - A high-level deep learning library with support for JAX, TensorFlow, and PyTorch backends.
    *   [tensorflow (⭐200k)](https://github.com/tensorflow/tensorflow) - An end-to-end machine learning platform from Google.
*   Reinforcement Learning
    *   [gymnasium (⭐13k)](https://github.com/Farama-Foundation/Gymnasium) - A standard API for reinforcement learning environments with popular reference environments ([gym (⭐37k)](https://github.com/openai/gym) successor).
    *   [stable-baselines3 (⭐14k)](https://github.com/DLR-RM/stable-baselines3) - PyTorch implementations of Stable Baselines (deep) reinforcement learning algorithms.

### Machine Learning

*Libraries for machine learning. Also see [awesome-machine-learning (⭐75k)](https://github.com/josephmisiti/awesome-machine-learning#python).*

*   General
    *   [scikit-learn (⭐68k)](https://github.com/scikit-learn/scikit-learn) - The most popular Python library for machine learning with extensive documentation and community support.
    *   [imbalanced-learn (⭐7.1k)](https://github.com/scikit-learn-contrib/imbalanced-learn) - Resampling techniques for imbalanced datasets, compatible with scikit-learn.
    *   [feature-engine (⭐2.3k)](https://github.com/feature-engine/feature_engine) - sklearn-compatible API with the widest toolset for feature engineering and selection.
*   Gradient Boosting
    *   [xgboost (⭐29k)](https://github.com/dmlc/xgboost) - A scalable, portable, and distributed gradient boosting library.
    *   [lightgbm (⭐19k)](https://github.com/lightgbm-org/LightGBM) - A fast, distributed, high-performance gradient boosting framework.
    *   [catboost (⭐9.3k)](https://github.com/catboost/catboost) - A fast, scalable, high-performance gradient boosting on decision trees library.
*   Time Series Forecasting
    *   [prophet (⭐21k)](https://github.com/meta/prophet) - A tool for producing forecasts for time series with multiple seasonality and trend changes.
    *   [statsforecast (⭐5k)](https://github.com/Nixtla/statsforecast) - Fast statistical forecasting models such as ARIMA, ETS, and Theta.
    *   [sktime (⭐10k)](https://github.com/sktime/sktime) - A unified scikit-learn-style framework for forecasting and other time-series learning tasks.
    *   [timesfm (⭐37k)](https://github.com/google-research/timesfm) - A pretrained foundation model from Google Research for time-series forecasting, with non-commercial default weights.
*   Hyperparameter Optimization
    *   [optuna (⭐15k)](https://github.com/optuna/optuna) - A hyperparameter optimization framework with define-by-run search spaces and pruning of unpromising trials.
    *   [hyperopt (⭐7.6k)](https://github.com/hyperopt/hyperopt) - Distributed asynchronous hyperparameter optimization with Tree-structured Parzen Estimators.
*   Experiment Tracking
    *   [mlflow (⭐29k)](https://github.com/mlflow/mlflow) - An open-source platform for tracking experiments, managing models, and evaluating LLM apps.

### Natural Language Processing

*Libraries for working with human languages.*

*   General
    *   [nltk (⭐15k)](https://github.com/nltk/nltk) - A leading platform for building Python programs to work with human language data.
    *   [spacy (⭐34k)](https://github.com/explosion/spaCy) - A library for industrial-strength natural language processing in Python and Cython.
    *   [gensim (⭐17k)](https://github.com/piskvorky/gensim) - Topic Modeling for Humans.
    *   [stanza (⭐8k)](https://github.com/stanfordnlp/stanza) - The Stanford NLP Group's official Python library, supporting 60+ languages.
*   Chinese
    *   [jieba (⭐35k)](https://github.com/fxsjy/jieba) - The most popular Chinese text segmentation library.
    *   [pypinyin (⭐5.4k)](https://github.com/mozillazg/python-pinyin) - Convert Chinese hanzi (漢字) to pinyin (拼音).
    *   [OpenCC (⭐10k)](https://github.com/BYVoid/OpenCC) - Traditional/Simplified Chinese conversion with regional variants and phrase-level rules.
    *   [pangu.py (⭐283)](https://github.com/vinta/pangu.py) - Paranoid text spacing.

### Computer Vision

*Libraries for image and video analysis, object detection, and OCR. Also see [Image Processing](#image-processing).*

*   General
    *   [opencv-python (⭐5.5k)](https://github.com/opencv/opencv-python) - Open Source Computer Vision Library.
    *   [ultralytics (⭐64k)](https://github.com/ultralytics/ultralytics) - Ultralytics YOLO for object detection, segmentation, pose estimation, classification, and tracking.
    *   [kornia (⭐13k)](https://github.com/kornia/kornia) - Open-source differentiable computer vision library for PyTorch.
    *   [fiftyone (⭐11k)](https://github.com/voxel51/fiftyone) - The open-source tool for building high-quality datasets and computer vision models.
*   OCR
    *   [pytesseract (⭐6.4k)](https://github.com/madmaze/pytesseract) - A wrapper for the [Tesseract OCR (⭐78k)](https://github.com/tesseract-ocr/tesseract) engine.
    *   [easyocr (⭐30k)](https://github.com/JaidedAI/EasyOCR) - Ready-to-use OCR with 80+ languages supported.
    *   [paddleocr (⭐95k)](https://github.com/PaddlePaddle/PaddleOCR) - Multilingual OCR and document parsing toolkit based on PaddlePaddle.

### Recommender Systems

*Libraries for building recommender systems.*

*   [annoy (⭐14k)](https://github.com/spotify/annoy) - Approximate Nearest Neighbors in C++/Python optimized for memory usage.
*   [implicit (⭐3.9k)](https://github.com/benfred/implicit) - A fast Python implementation of collaborative filtering for implicit datasets.
*   [scikit-surprise (⭐6.8k)](https://github.com/NicolasHug/Surprise) - A scikit for building and analyzing recommender systems.

**Web Development**

### Web Frameworks

*Traditional full stack web frameworks. Also see [Web APIs](#web-apis).*

*   Synchronous
    *   [flask (⭐74k)](https://github.com/pallets/flask) - A microframework for Python.
        *   [awesome-flask (⭐13k)](https://github.com/humiaozuzu/awesome-flask)
    *   [django (⭐90k)](https://github.com/django/django) - A high-level web framework that encourages rapid development and clean, pragmatic design.
        *   [awesome-django (⭐11k)](https://github.com/wsvincent/awesome-django)
    *   [bottle (⭐8.8k)](https://github.com/bottlepy/bottle) - A fast and simple micro-framework distributed as a single file with no dependencies.
    *   [pyramid (⭐4.1k)](https://github.com/Pylons/pyramid) - A small, fast, down-to-earth, open source Python web framework.
    *   [fasthtml (⭐7.1k)](https://github.com/AnswerDotAI/fasthtml) - The fastest way to create an HTML app.
*   Asynchronous
    *   [starlette (⭐13k)](https://github.com/Kludex/starlette) - A lightweight ASGI framework and toolkit for building high-performance async services.
    *   [tornado (⭐22k)](https://github.com/tornadoweb/tornado) - A web framework and asynchronous networking library.
    *   [litestar (⭐8.6k)](https://github.com/litestar-org/litestar) - Production-ready, capable and extensible ASGI web framework.
    *   [reflex (⭐29k)](https://github.com/reflex-dev/reflex) - A framework for building reactive, full-stack web applications entirely with Python.

### Web APIs

*Libraries for building RESTful, GraphQL, and RPC APIs. Also see [Web Frameworks](#web-frameworks).*

*   Django
    *   [django-rest-framework (⭐30k)](https://github.com/encode/django-rest-framework) - A powerful and flexible toolkit to build web APIs.
    *   [django-ninja (⭐9.3k)](https://github.com/vitalik/django-ninja) - Fast, Django REST framework based on type hints and Pydantic.
    *   [strawberry-django (⭐505)](https://github.com/strawberry-graphql/strawberry-django) - Strawberry GraphQL integration with Django.
    *   [django-modern-rest (⭐1.6k)](https://github.com/wemake-services/django-modern-rest) - Modern REST with speed, types, async, `msgspec`, `pydantic` and other goodies.
*   Flask
    *   [flask-restx (⭐2.2k)](https://github.com/python-restx/flask-restx) - Fully featured framework for fast, easy and documented API development with Flask.
    *   [flask-smorest (⭐718)](https://github.com/marshmallow-code/flask-smorest) - A Flask/Marshmallow-based REST API framework with automatic OpenAPI documentation.
    *   [apiflask (⭐1.1k)](https://github.com/apiflask/apiflask) - A lightweight Python web API framework based on Flask, supporting marshmallow schemas and Pydantic models.
*   Framework Agnostic
    *   [fastapi (⭐106k)](https://github.com/fastapi/fastapi) - A modern, fast web framework for building APIs with standard Python type hints.
    *   [strawberry (⭐4.7k)](https://github.com/strawberry-graphql/strawberry) - A GraphQL library that leverages Python type annotations for schema definition.
    *   [connexion (⭐4.6k)](https://github.com/spec-first/connexion) - A spec-first framework that handles requests based on your OpenAPI specification.
*   RPC
    *   [grpcio (⭐46k)](https://github.com/grpc/grpc) - HTTP/2-based RPC framework with Python bindings, built by Google.

### Web Servers

*ASGI and WSGI compatible web servers.*

*   ASGI
    *   [uvicorn (⭐11k)](https://github.com/Kludex/uvicorn) - A lightning-fast ASGI server implementation.
    *   [granian (⭐5.9k)](https://github.com/emmett-framework/granian) - A Rust HTTP server for Python apps built on Hyper and Tokio, supporting WSGI/ASGI/RSGI.
    *   [hypercorn (⭐1.6k)](https://github.com/pgjones/hypercorn) - An ASGI and WSGI server based on Hyper libraries and inspired by Gunicorn.
*   WSGI
    *   [gunicorn (⭐11k)](https://github.com/benoitc/gunicorn) - A pre-fork WSGI server with a native ASGI worker, ported from Ruby's Unicorn project.
    *   [waitress (⭐1.6k)](https://github.com/Pylons/waitress) - Multi-threaded, powers Pyramid.

### WebSocket

*Libraries for working with WebSocket.*

*   Servers and Clients
    *   [websockets (⭐5.8k)](https://github.com/python-websockets/websockets) - A library for building WebSocket servers and clients with a focus on correctness and simplicity.
    *   [autobahn-python (⭐2.5k)](https://github.com/crossbario/autobahn-python) - WebSocket & WAMP for Python on Twisted and [asyncio](https://docs.python.org/3/library/asyncio.html).
*   Framework Integrations
    *   [channels (⭐6.4k)](https://github.com/django/channels) - Brings WebSocket, long-poll HTTP, and other async support to Django.
    *   [flask-socketio (⭐5.5k)](https://github.com/miguelgrinberg/Flask-SocketIO) - Socket.IO integration for Flask applications.
*   WebRTC
    *   [aiortc (⭐5.1k)](https://github.com/aiortc/aiortc) - A WebRTC and ORTC implementation for asyncio, with audio, video, and data channels.

### Template Engines

*Libraries for rendering text and HTML from templates.*

*   [jinja (⭐12k)](https://github.com/pallets/jinja) - A modern and designer-friendly templating language.
*   [mako (⭐467)](https://github.com/sqlalchemy/mako) - Hyperfast and lightweight templating for the Python platform.

### Web Asset Management

*Tools for managing, storing, compressing and minifying website assets.*

*   [whitenoise (⭐2.8k)](https://github.com/evansd/whitenoise) - Simplified static file serving for WSGI apps, with compression and caching headers.
*   [django-storages (⭐3k)](https://github.com/jschneier/django-storages) - A collection of custom storage back ends for Django.
*   [django-compressor (⭐2.9k)](https://github.com/django-compressor/django-compressor) - Compresses linked and inline JavaScript or CSS into a single cached file.

### Authentication

*Libraries for implementing authentication schemes.*

*   OAuth
    *   [oauthlib (⭐3k)](https://github.com/oauthlib/oauthlib) - A generic and thorough implementation of the OAuth request-signing logic.
    *   [authlib (⭐5.5k)](https://github.com/authlib/authlib) - A comprehensive library for building OAuth, OpenID Connect, and JWT/JWS/JWE/JWK/JWA.
    *   [django-allauth (⭐10k)](https://github.com/pennersr/django-allauth) - Authentication app for Django that "just works."
    *   [django-oauth-toolkit (⭐3.4k)](https://github.com/django-oauth/django-oauth-toolkit) - An OAuth 2.0 authorization server for Django.
*   JWT
    *   [pyjwt (⭐5.7k)](https://github.com/jpadilla/pyjwt) - JSON Web Token implementation in Python.
*   Permissions
    *   [django-guardian (⭐3.9k)](https://github.com/django-guardian/django-guardian) - Implementation of per-object permissions for Django.
    *   [django-rules (⭐2k)](https://github.com/dfunckt/django-rules) - A tiny but powerful app for object-level permissions in Django, without a database.

### Admin Panels

*Libraries for administrative interfaces.*

*   [flask-admin (⭐6.1k)](https://github.com/pallets-eco/flask-admin) - Simple and extensible administrative interface framework for Flask.
*   [django-unfold (⭐3.8k)](https://github.com/unfoldadmin/django-unfold) - A modern Django admin theme for building dashboards, internal tools, and business applications.
*   [sqladmin (⭐2.9k)](https://github.com/smithyhq/sqladmin) - An admin interface for SQLAlchemy models in FastAPI and Starlette.
*   [django-grappelli (⭐4k)](https://github.com/sehmaschine/django-grappelli) - A jazzy skin for the Django Admin-Interface.

### CMS

*Content Management Systems.*

*   [wagtail (⭐21k)](https://github.com/wagtail/wagtail) - A Django content management system.
*   [django-cms (⭐11k)](https://github.com/django-cms/django-cms) - The easy-to-use and developer-friendly enterprise CMS powered by Django.

### ERP

*Enterprise resource planning frameworks.*

*   [odoo (⭐57k)](https://github.com/odoo/odoo) - A suite of open source business apps: CRM, e-commerce, accounting, inventory, and thousands of community modules.

### Static Site Generators

*A static site generator is software that takes text and templates as input and produces HTML files as output. Also see [Documentation](#documentation).*

*   [pelican (⭐13k)](https://github.com/getpelican/pelican) - Static site generator that supports Markdown and reST syntax.
*   [nikola (⭐2.7k)](https://github.com/getnikola/nikola) - A static website and blog generator.

**HTTP & Scraping**

### HTTP Clients

*Libraries for working with HTTP.*

*   General
    *   [requests (⭐55k)](https://github.com/psf/requests) - HTTP Requests for Humans.
    *   [aiohttp (⭐17k)](https://github.com/aio-libs/aiohttp) - Asynchronous HTTP client/server framework for asyncio and Python.
    *   [httpx2 (⭐1.7k)](https://github.com/pydantic/httpx2) - HTTP/1.1 and HTTP/2 client with sync and async APIs, maintained by Pydantic ([httpx (⭐16k)](https://github.com/encode/httpx) fork).
    *   [urllib3 (⭐4.1k)](https://github.com/urllib3/urllib3) - An HTTP library with thread-safe connection pooling, file post, and more.
    *   [httpx (⭐16k)](https://github.com/encode/httpx) - A next-generation HTTP client for Python.
*   URL Manipulation
    *   [yarl (⭐1.5k)](https://github.com/aio-libs/yarl) - Yet another URL library.

### Web Scraping

*Libraries to automate web scraping and extract web content. Also see [HTML Manipulation](#html-manipulation).*

*   Frameworks
    *   [browser-use (⭐123k)](https://github.com/browser-use/browser-use) - Make websites accessible for AI agents with easy browser automation.
    *   [scrapy (⭐66k)](https://github.com/scrapy/scrapy) - A fast high-level web crawling and scraping framework.
    *   [crawl4ai (⭐89k)](https://github.com/unclecode/crawl4ai) - An open-source, LLM-friendly web crawler that provides lightning-fast, structured data extraction specifically designed for AI agents.
    *   [firecrawl-py (⭐220k)](https://github.com/firecrawl/firecrawl) - Search the web, scrape pages into Markdown or structured data and crawl whole sites.
    *   [scrapling (⭐110k)](https://github.com/D4Vinci/Scrapling) - An adaptive scraping framework whose selectors relocate elements after page changes, with stealth fetchers and spiders.
*   Content Extraction
    *   [markdownify (⭐2.3k)](https://github.com/matthewwithanm/python-markdownify) - Convert HTML to Markdown, with customizable tag handling.
    *   [feedparser (⭐2.5k)](https://github.com/kurtmckee/feedparser) - Universal feed parser.
    *   [trafilatura (⭐7.4k)](https://github.com/adbar/trafilatura) - A tool for gathering text and metadata from the web, with built-in content filtering.

### Email

*Libraries for sending email.*

*   [aiosmtplib (⭐440)](https://github.com/cole/aiosmtplib) - An asyncio SMTP client.
*   [django-anymail (⭐1.9k)](https://github.com/anymail/django-anymail) - Django email backends and webhooks for transactional email services such as Amazon SES, Brevo, Mailgun, Postmark, and Resend.
*   [yagmail (⭐2.7k)](https://github.com/kootenpv/yagmail) - Yet another Gmail/SMTP client.

**Database & Storage**

### ORM

*Libraries that implement Object-Relational Mapping or data mapping techniques. Also see [Database Drivers](#database-drivers) and [Database](#database).*

*   Relational Databases
    *   [sqlalchemy (⭐12k)](https://github.com/sqlalchemy/sqlalchemy) - The Python SQL Toolkit and Object Relational Mapper.
        *   [awesome-sqlalchemy (⭐3.1k)](https://github.com/dahlia/awesome-sqlalchemy)
    *   [django.db.models (⭐90k)](https://github.com/django/django) - (part of Django) The Django [ORM](https://docs.djangoproject.com/en/stable/topics/db/models/).
    *   [peewee (⭐12k)](https://github.com/coleifer/peewee) - A small, expressive ORM.
    *   [sqlmodel (⭐19k)](https://github.com/fastapi/sqlmodel) - SQLModel is based on Python type annotations, and powered by Pydantic and SQLAlchemy.
*   NoSQL Databases
    *   [pynamodb (⭐2.6k)](https://github.com/pynamodb/PynamoDB) - A Pythonic interface for [Amazon DynamoDB](https://aws.amazon.com/dynamodb/).
    *   [mongoengine (⭐4.3k)](https://github.com/MongoEngine/mongoengine) - A Python object-document mapper for working with MongoDB.
    *   [beanie (⭐2.7k)](https://github.com/BeaniePlatform/beanie) - An asynchronous Python object-document mapper (ODM) for MongoDB.
    *   [django-mongodb-backend (⭐230)](https://github.com/mongodb/django-mongodb-backend) - Official MongoDB database backend for Django.

### Database Drivers

*Libraries for connecting and operating databases. Also see [ORM](#orm) and [Database](#database).*

*   MySQL - [awesome-mysql (⭐2.6k)](https://github.com/shlomi-noach/awesome-mysql)
    *   [pymysql (⭐7.9k)](https://github.com/PyMySQL/PyMySQL) - A pure-Python MySQL and MariaDB client library, based on PEP 249.
    *   [mysqlclient (⭐2.5k)](https://github.com/PyMySQL/mysqlclient) - MySQL and MariaDB connector ([MySQLdb1 (⭐660)](https://github.com/farcepest/MySQLdb1) fork).
*   PostgreSQL - [awesome-postgres (⭐12k)](https://github.com/dhamaniasad/awesome-postgres)
    *   [psycopg (⭐2.6k)](https://github.com/psycopg/psycopg) - A PostgreSQL adapter for Python, the successor to psycopg2.
    *   [asyncpg (⭐8.1k)](https://github.com/MagicStack/asyncpg) - A fast PostgreSQL database client library for Python/asyncio.
    *   [pgvector (⭐1.6k)](https://github.com/pgvector/pgvector-python) - pgvector support for Python, adding vector types and similarity search to psycopg, asyncpg, SQLAlchemy, and Django.
*   SQLite - [awesome-sqlite (⭐414)](https://github.com/planetopendata/awesome-sqlite)
    *   [sqlite3](https://docs.python.org/3/library/sqlite3.html) - (Python standard library) SQLite interface compliant with DB-API 2.0.
    *   [apsw (⭐961)](https://github.com/rogerbinns/apsw) - Another Python SQLite Wrapper, exposing the complete SQLite C API.
    *   [sqlite-utils (⭐2.3k)](https://github.com/simonw/sqlite-utils) - Python CLI utility and library for manipulating SQLite databases.
*   ClickHouse
    *   [clickhouse-connect (⭐543)](https://github.com/ClickHouse/clickhouse-connect) - The official ClickHouse client, with SQLAlchemy and Superset connectors.
    *   [clickhouse-driver (⭐1.3k)](https://github.com/mymarilyn/clickhouse-driver) - Python driver with native interface for ClickHouse.
*   Other Relational Databases
    *   [pyodbc (⭐3.1k)](https://github.com/mkleehammer/pyodbc) - An ODBC bridge for connecting to SQL Server and any other ODBC-accessible database.
    *   [oracledb (⭐459)](https://github.com/oracle/python-oracledb) - The official Python driver for Oracle Database, successor to cx\_Oracle.
    *   [mssql-python (⭐487)](https://github.com/microsoft/mssql-python) - Official Microsoft driver for SQL Server and Azure SQL.
*   NoSQL Databases
    *   [redis (⭐14k)](https://github.com/redis/redis-py) - The Python client for Redis.
    *   [pymongo (⭐4.4k)](https://github.com/mongodb/mongo-python-driver) - The official Python client for MongoDB.
    *   [neo4j (⭐1.1k)](https://github.com/neo4j/neo4j-python-driver) - The official Python driver for the Neo4j graph database.
    *   [cassandra-driver (⭐1.4k)](https://github.com/apache/cassandra-python-driver) - The Python driver for Apache Cassandra.

### Database

*In-process databases usable directly from Python. Also see [ORM](#orm) and [Database Drivers](#database-drivers).*

*   Analytical
    *   [duckdb (⭐44k)](https://github.com/duckdb/duckdb) - An in-process SQL OLAP database management system, optimized for analytics and fast queries, similar to SQLite but for analytical workloads.
    *   [chdb (⭐2.9k)](https://github.com/chdb-io/chdb) - In-process OLAP SQL engine with the full ClickHouse dialect, zero-copy pandas/Arrow interop, and federation to remote ClickHouse clusters via `remoteSecure()`.
*   Vector
    *   [lancedb (⭐12k)](https://github.com/lancedb/lancedb) - A developer-friendly embedded retrieval library for multimodal AI.
    *   [chromadb (⭐30k)](https://github.com/chroma-core/chroma) - An open-source embedding database for building AI applications with semantic search.
    *   [zvec (⭐16k)](https://github.com/alibaba/zvec) - A lightweight, in-process vector database that embeds directly into applications.
*   Key-Value & Document
    *   [tinydb (⭐7.6k)](https://github.com/msiemens/tinydb) - A tiny, document-oriented database.

### Caching

*Libraries for caching data.*

*   General
    *   [cachetools (⭐2.8k)](https://github.com/tkem/cachetools) - Extensible memoizing collections and decorators.
    *   [diskcache (⭐2.9k)](https://github.com/grantjenks/python-diskcache) - SQLite and file-backed cache backend, compatible with Django.
    *   [dogpile.cache (⭐302)](https://github.com/sqlalchemy/dogpile.cache) - A caching API for Redis, Memcached, and others, with coordinated value regeneration.
*   HTTP Responses
    *   [hishel (⭐425)](https://github.com/karpetrosyan/hishel) - RFC 9111-compliant HTTP caching for clients like httpx and requests and servers like FastAPI, with sync and async support.
*   Django
    *   [django-redis (⭐3.1k)](https://github.com/jazzband/django-redis) - Full-featured Redis cache backend for Django.
    *   [django-cacheops (⭐2.3k)](https://github.com/Suor/django-cacheops) - A slick ORM cache with automatic granular event-driven invalidation.

### Search

*Libraries and software for indexing and performing search queries on data.*

*   Full-Text Search
    *   [opensearch-py (⭐476)](https://github.com/opensearch-project/opensearch-py) - The official low-level Python client for [OpenSearch](https://opensearch.org/).
    *   [elasticsearch (⭐4.4k)](https://github.com/elastic/elasticsearch-py) - The official low-level Python client for [Elasticsearch](https://www.elastic.co/elasticsearch).
    *   [meilisearch (⭐608)](https://github.com/meilisearch/meilisearch-python) - The official Python client for the [Meilisearch](https://www.meilisearch.com/) search engine.
    *   [django-haystack (⭐3.7k)](https://github.com/django-haystack/django-haystack) - Modular search for Django.
*   Vector Search
    *   [faiss-cpu (⭐42k)](https://github.com/facebookresearch/faiss) - A library for efficient similarity search and clustering of dense vectors.

### Serialization

*Libraries for serializing complex data types.*

*   Data Formats
    *   [msgpack (⭐2.1k)](https://github.com/msgpack/msgpack-python) - MessagePack serializer implementation for Python.
    *   [orjson (⭐8.3k)](https://github.com/ijl/orjson) - Fast, correct JSON library.
    *   [marshmallow (⭐7.2k)](https://github.com/marshmallow-code/marshmallow) - A lightweight library for converting complex objects to and from simple Python datatypes.
    *   [msgspec (⭐4.3k)](https://github.com/msgspec/msgspec) - A fast serialization and validation library supporting JSON, MessagePack, YAML, and TOML.
*   Object Pickling
    *   [cloudpickle (⭐2k)](https://github.com/cloudpipe/cloudpickle) - Extends pickle to functions, lambdas, and interactively defined classes, for shipping code to remote workers.
    *   [dill (⭐2.5k)](https://github.com/uqfoundation/dill) - Extends pickle to serialize almost any object, including closures and interpreter sessions.

**Data & Science**

### Data Analysis

*Libraries for data analysis.*

*   [pandas (⭐51k)](https://github.com/pandas-dev/pandas) - A library providing high-performance, easy-to-use data structures and data analysis tools.
*   [polars (⭐41k)](https://github.com/pola-rs/polars) - A fast DataFrame library implemented in Rust with a Python API.
*   [ibis-framework (⭐6.7k)](https://github.com/ibis-project/ibis) - A portable Python dataframe library with a single API for 20+ backends.

### Data Ingestion / ETL

*Libraries for data extraction, transformation, and loading pipelines across multiple sources and destinations.*

*   General
    *   [awswrangler (⭐4.1k)](https://github.com/aws/aws-sdk-pandas) - Pandas integration with AWS services like Athena, Glue, Redshift, S3, and DynamoDB.
    *   [dlt (⭐6.2k)](https://github.com/dlt-hub/dlt) - A Python library for building data pipelines with automatic schema inference, incremental loading, and support for multiple sources and destinations.
*   Financial Data
    *   [yfinance (⭐26k)](https://github.com/ranaroussi/yfinance) - Easy Pythonic way to download market and financial data from Yahoo Finance.
    *   [akshare (⭐24k)](https://github.com/akfamily/akshare) - A financial data interface library, with data provided for academic research only.
    *   [edgartools (⭐3k)](https://github.com/dgunning/edgartools) - Downloads SEC EDGAR filings and XBRL financial statements as structured data.
    *   [openbb (⭐77k)](https://github.com/openbq-org/OpenBB) - A financial data platform for analysts, quants and AI agents.

### Data Validation

*Libraries for validating data.*

*   [pydantic (⭐30k)](https://github.com/pydantic/pydantic) - Data validation using Python type hints.
*   [jsonschema (⭐5k)](https://github.com/python-jsonschema/jsonschema) - An implementation of [JSON Schema](https://json-schema.org/) for Python.
*   [great-expectations (⭐12k)](https://github.com/fivetran/great_expectations) - A data quality framework for validating and documenting data with declarative expectations.
*   [pandera (⭐4.6k)](https://github.com/unionai-oss/pandera) - A data validation library for dataframes, with support for pandas, polars, PySpark, and more.

### Data Visualization

*Libraries for visualizing data. Also see [awesome-javascript (⭐35k)](https://github.com/sorrycc/awesome-javascript#data-visualization).*

*   Plotting
    *   [matplotlib (⭐24k)](https://github.com/matplotlib/matplotlib) - A comprehensive library for creating static, animated, and interactive visualizations.
    *   [plotly (⭐19k)](https://github.com/plotly/plotly.py) - Interactive graphing library for Python.
    *   [seaborn (⭐14k)](https://github.com/mwaskom/seaborn) - Statistical data visualization using Matplotlib.
    *   [altair (⭐11k)](https://github.com/vega/altair) - Declarative statistical visualization library for Python.
    *   [bokeh (⭐21k)](https://github.com/bokeh/bokeh) - Interactive web plotting for Python.
*   Graphs and Maps
    *   [graphviz (⭐1.8k)](https://github.com/xflr6/graphviz) - Simple Python interface for creating and rendering Graphviz graphs.
    *   [cartopy (⭐1.6k)](https://github.com/SciTools/cartopy) - A cartographic Python library with matplotlib support.
    *   [graphify (⭐165k)](https://github.com/Graphify-Labs/graphify) - Turns code, SQL schemas, docs, papers, images, or videos into a queryable knowledge graph.
*   Dashboards and Apps
    *   [streamlit (⭐47k)](https://github.com/streamlit/streamlit) - A framework which lets you build dashboards, generate reports, or create chat apps in minutes.
    *   [dash (⭐25k)](https://github.com/plotly/dash) - A framework for building data apps and dashboards in pure Python, built on Plotly.
    *   [gradio (⭐44k)](https://github.com/gradio-app/gradio) - Build and share machine learning apps, all in Python.

### Geolocation

*Libraries for geocoding addresses and working with latitudes and longitudes.*

*   [geopandas (⭐5.3k)](https://github.com/geopandas/geopandas) - Python tools for geographic data (GeoSeries/GeoDataFrame) built on pandas.
*   [geopy (⭐4.9k)](https://github.com/geopy/geopy) - Python Geocoding Toolbox.
*   [geojson (⭐1k)](https://github.com/jazzband/geojson) - Python bindings and utilities for GeoJSON.
*   [geodjango (⭐90k)](https://github.com/django/django) - (part of Django) A world-class [geographic web framework](https://docs.djangoproject.com/en/stable/ref/contrib/gis/).

### Science

*Libraries for scientific computing. Also see [Python-for-Scientists (⭐380)](https://github.com/TomNicholas/Python-for-Scientists).*

*   Core
    *   [numpy (⭐34k)](https://github.com/numpy/numpy) - A fundamental package for scientific computing with Python.
    *   [scipy (⭐15k)](https://github.com/scipy/scipy) - Fundamental algorithms for scientific computing in Python.
    *   [numba (⭐11k)](https://github.com/numba/numba) - A NumPy-aware JIT compiler for Python, using LLVM.
*   Symbolic Mathematics
    *   [sympy (⭐15k)](https://github.com/sympy/sympy) - A Python library for symbolic mathematics.
*   Statistics
    *   [statsmodels (⭐12k)](https://github.com/statsmodels/statsmodels) - Statistical modeling and econometrics in Python.
    *   [pgmpy (⭐3.4k)](https://github.com/pgmpy/pgmpy) - A Python library for causal and probabilistic reasoning with graphical models.
*   Biology and Chemistry
    *   [rdkit (⭐3.8k)](https://github.com/rdkit/rdkit) - Cheminformatics and machine learning software.
    *   [biopython (⭐5.3k)](https://github.com/biopython/biopython) - Biopython is a set of freely available tools for biological computation.
*   Physics and Engineering
    *   [pint (⭐2.8k)](https://github.com/hgrecco/pint) - Operate and manipulate physical quantities with units and dimensional analysis.
    *   [astropy (⭐5.5k)](https://github.com/astropy/astropy) - A community Python library for astronomy.
    *   [obspy (⭐1.4k)](https://github.com/obspy/obspy) - A Python toolbox for seismology.
*   Simulation and Modeling
    *   [pymc (⭐9.9k)](https://github.com/pymc-devs/pymc) - Probabilistic programming and Bayesian modeling in Python.
    *   [simpy](https://gitlab.com/team-simpy/simpy) - A process-based discrete-event simulation framework.
    *   [mesa (⭐4k)](https://github.com/mesa/mesa) - An agent-based modeling framework for building, analyzing, and visualizing complex system simulations.
*   Graphs and Networks
    *   [networkx (⭐17k)](https://github.com/networkx/networkx) - High-productivity software for complex networks.
*   Computational Geometry
    *   [shapely (⭐4.6k)](https://github.com/shapely/shapely) - Manipulation and analysis of geometric objects in the Cartesian plane.
    *   [trimesh (⭐3.8k)](https://github.com/mikedh/trimesh) - Loads, analyzes, and edits triangular meshes, such as STL files.
    *   [cadquery (⭐6.4k)](https://github.com/CadQuery/cadquery) - A parametric CAD scripting framework built on Open Cascade.
    *   [build123d (⭐4.3k)](https://github.com/build123d/build123d) - A Pythonic CAD library derived from CadQuery.
*   Other
    *   [colour-science (⭐2.7k)](https://github.com/colour-science/colour) - Implementing a comprehensive number of colour theory transformations and algorithms.
    *   [manim (⭐45k)](https://github.com/ManimCommunity/manim) - An animation engine for explanatory math videos.

### Quantum Computing

*Libraries for quantum computing.*

*   [qiskit (⭐8.1k)](https://github.com/Qiskit/qiskit) - An IBM-backed quantum SDK for building, simulating, and running circuits on real quantum hardware.
*   [qutip (⭐2.1k)](https://github.com/qutip/qutip) - Simulates the dynamics of closed and open quantum systems.
*   [pennylane (⭐3.6k)](https://github.com/PennyLaneAI/pennylane) - A cross-platform library for quantum computing, quantum ML, and quantum chemistry.
*   [cirq (⭐5.1k)](https://github.com/quantumlib/Cirq) - A Google-developed framework focused on hardware-aware quantum circuit design for NISQ devices.

**Developer Tools**

### Algorithms and Design Patterns

*Python implementations of data structures, algorithms and design patterns. Also see [awesome-algorithms (⭐26k)](https://github.com/tayllan/awesome-algorithms).*

*   Algorithms
    *   [sortedcontainers (⭐4k)](https://github.com/grantjenks/python-sortedcontainers) - Fast and pure-Python implementation of sorted collections.
    *   [algorithms (⭐26k)](https://github.com/keon/algorithms) - Minimal examples of data structures and algorithms.
    *   [thealgorithms (⭐227k)](https://github.com/TheAlgorithms/Python) - All algorithms implemented in Python.
*   Design Patterns
    *   [python-patterns (⭐43k)](https://github.com/faif/python-patterns) - A collection of design patterns and idioms in Python.
    *   [python-statemachine (⭐1.3k)](https://github.com/fgmacedo/python-statemachine) - Expressive statecharts and finite state machines with a declarative API, in sync and async codebases.

### Interactive Interpreter

*Interactive Python interpreters (REPL).*

*   [ipython (⭐17k)](https://github.com/ipython/ipython) - A powerful interactive Python shell, and the kernel behind Jupyter notebooks.
*   [notebook (⭐14k)](https://github.com/jupyter/notebook) - A web-based notebook environment for interactive computing.
    *   [awesome-jupyter (⭐4.7k)](https://github.com/markusschanta/awesome-jupyter)
*   [marimo (⭐24k)](https://github.com/marimo-team/marimo) - A reactive notebook for Python, stored as pure Python and runnable as a script or app.
*   [ptpython (⭐5.5k)](https://github.com/prompt-toolkit/ptpython) - Advanced Python REPL built on top of the [python-prompt-toolkit (⭐11k)](https://github.com/prompt-toolkit/python-prompt-toolkit).

### Code Analysis

*Tools for static analysis, linters and code quality checkers. Also see [awesome-static-analysis (⭐15k)](https://github.com/analysis-tools-dev/static-analysis).*

*   General
    *   [import-linter (⭐1.3k)](https://github.com/import-linter/import-linter) - A linter that enforces architectural constraints on imports between Python modules.
    *   [vulture (⭐5.1k)](https://github.com/jendrikseipp/vulture) - A tool for finding and analyzing dead Python code.
    *   [deptry (⭐1.5k)](https://github.com/osprey-oss/deptry) - A tool that finds unused, missing, and transitive dependencies in a project.
    *   [complexipy (⭐955)](https://github.com/rohaquinlop/complexipy) - Cognitive complexity analysis for Python code, written in Rust.
*   Git Hooks
    *   [pre-commit (⭐16k)](https://github.com/pre-commit/pre-commit) - A framework for managing and maintaining multi-language pre-commit hooks.
    *   [prek (⭐8.9k)](https://github.com/j178/prek) - A fast Git hook manager that runs existing pre-commit configs, written in Rust.
*   Linters and Formatters
    *   [ruff (⭐52k)](https://github.com/astral-sh/ruff) - An extremely fast Python linter and code formatter.
    *   [black (⭐42k)](https://github.com/psf/black) - The uncompromising Python code formatter.
    *   [isort (⭐7k)](https://github.com/PyCQA/isort) - A tool and library for sorting and grouping Python imports.
    *   [flake8 (⭐3.8k)](https://github.com/PyCQA/flake8) - A wrapper around `pycodestyle`, `pyflakes` and McCabe.
        *   [awesome-flake8-extensions (⭐1.3k)](https://github.com/DmytroLitvinov/awesome-flake8-extensions)
    *   [pylint (⭐5.8k)](https://github.com/pylint-dev/pylint) - A fully customizable source code analyzer.
    *   [bandit (⭐8.4k)](https://github.com/PyCQA/bandit) - A tool designed to find common security issues in Python code.
*   Refactoring
    *   [libcst (⭐2k)](https://github.com/Instagram/LibCST) - A syntax tree parser for writing codemods that keep comments and formatting.
    *   [rope (⭐2.3k)](https://github.com/python-rope/rope) - A Python refactoring library for renaming, moving, and extracting code.
    *   [ast-grep-cli (⭐17k)](https://github.com/ast-grep/ast-grep) - A CLI tool for structural code search, linting, and rewriting based on syntax trees.
*   Type Checkers - [awesome-python-typing (⭐2k)](https://github.com/typeddjango/awesome-python-typing)
    *   [mypy (⭐21k)](https://github.com/python/mypy) - A static type checker for Python.
    *   [ty (⭐21k)](https://github.com/astral-sh/ty) - An extremely fast Python type checker and language server.
    *   [pyright (⭐16k)](https://github.com/microsoft/pyright) - Full-featured static type checker for Python from Microsoft, the engine behind Pylance.
    *   [pyrefly (⭐7.3k)](https://github.com/pyrefly-org/pyrefly) - A fast type checker and language server for Python.

### Testing

*Libraries for testing codebases. Also see [Mocking and Test Data](#mocking-and-test-data) and [awesome-python-testing (⭐323)](https://github.com/cleder/awesome-python-testing).*

*   Frameworks
    *   [pytest (⭐15k)](https://github.com/pytest-dev/pytest) - A mature, full-featured Python testing tool.
        *   [awesome-pytest (⭐582)](https://github.com/augustogoulart/awesome-pytest)
    *   [hypothesis (⭐9.5k)](https://github.com/HypothesisWorks/hypothesis) - An advanced QuickCheck-style property-based testing library.
    *   [robotframework (⭐12k)](https://github.com/robotframework/robotframework) - A generic test automation framework.
*   Test Runners
    *   [tox (⭐4k)](https://github.com/tox-dev/tox) - A generic virtual environment management and test command-line tool.
    *   [nox (⭐1.6k)](https://github.com/wntrblm/nox) - Flexible test automation for Python.
*   Browser Automation
    *   [playwright-python (⭐15k)](https://github.com/microsoft/playwright-python) - Python version of the Playwright testing and automation library.
    *   [selenium (⭐35k)](https://github.com/SeleniumHQ/selenium) - Python bindings for [Selenium](https://selenium.dev/) [WebDriver](https://selenium.dev/documentation/webdriver/).
    *   [stagehand (⭐26k)](https://github.com/browserbase/stagehand) - A browser automation SDK that mixes AI actions and data extraction with scripted steps.
    *   [seleniumbase (⭐13k)](https://github.com/seleniumbase/SeleniumBase) - A Python framework for web automation and testing, with stealth options.
*   Load Testing
    *   [locust (⭐28k)](https://github.com/locustio/locust) - Scalable user load testing tool written in Python.
*   Benchmarking
    *   [pytest-benchmark (⭐1.5k)](https://github.com/ionelmc/pytest-benchmark) - A pytest fixture for benchmarking code.
*   API Testing
    *   [schemathesis (⭐3.9k)](https://github.com/schemathesis/schemathesis) - Automatic property-based testing of web APIs from OpenAPI, GraphQL, or gRPC specs.
*   Integration Testing
    *   [testcontainers (⭐2.4k)](https://github.com/testcontainers/testcontainers-python) - Throwaway Docker containers for tests that need a real database or message broker.
*   Snapshot Testing
    *   [syrupy (⭐911)](https://github.com/syrupy-project/syrupy) - A pytest plugin that compares test output with saved snapshots.
    *   [inline-snapshot (⭐760)](https://github.com/15r10nk/inline-snapshot) - Snapshot testing that writes expected values into your test code.
*   Code Coverage
    *   [coverage (⭐3.4k)](https://github.com/coveragepy/coveragepy) - Code coverage measurement.

### Mocking and Test Data

*Libraries for mocking dependencies and generating test data. Also see [Testing](#testing).*

*   Mock
    *   [unittest.mock](https://docs.python.org/3/library/unittest.mock.html) - (Python standard library) A mocking and patching library.
    *   [moto (⭐8.8k)](https://github.com/getmoto/moto) - Mock AWS services in tests that use boto3.
    *   [fakeredis (⭐473)](https://github.com/cunla/fakeredis-py) - An in-memory fake Redis for testing redis-py and valkey-py code without a server.
    *   [time-machine (⭐1k)](https://github.com/adamchainz/time-machine) - Travel through time in your tests by mocking the current time at the C level.
*   HTTP Mocking
    *   [responses (⭐4.3k)](https://github.com/getsentry/responses) - A utility library for mocking out the requests Python library.
    *   [respx (⭐847)](https://github.com/lundberg/respx) - Mock HTTPX with request patterns and response side effects.
    *   [vcrpy (⭐3k)](https://github.com/kevin1024/vcrpy) - Record and replay HTTP interactions in your tests.
*   Object Factories
    *   [factory-boy (⭐3.8k)](https://github.com/FactoryBoy/factory_boy) - A test fixtures replacement for Python.
    *   [polyfactory (⭐1.5k)](https://github.com/litestar-org/polyfactory) - A mock data generation library based on type hints (continuation of `pydantic-factories`).
*   Fake Data
    *   [faker (⭐20k)](https://github.com/joke2k/faker) - A Python package that generates fake data.
    *   [mimesis (⭐4.9k)](https://github.com/lk-geimfari/mimesis) - A Python library for generating fake but realistic data in multiple languages and locales.

### Debugging Tools

*Libraries for debugging code.*

*   Debuggers
    *   [pdb](https://docs.python.org/3/library/pdb.html) - (Python standard library) An interactive source-code debugger, started by `breakpoint()`.
    *   [debugpy (⭐2.5k)](https://github.com/microsoft/debugpy) - A Debug Adapter Protocol debugger for Python, used by VS Code's Python Debugger extension.
    *   [ipdb (⭐2k)](https://github.com/gotcha/ipdb) - IPython-enabled [pdb](https://docs.python.org/3/library/pdb.html).
    *   [pudb (⭐3.3k)](https://github.com/inducer/pudb) - A full-screen, console-based Python debugger.
*   Tracing
    *   [viztracer (⭐7.8k)](https://github.com/gaogaotiantian/viztracer) - A low-overhead tool that traces and visualizes Python code execution.
    *   [icecream (⭐10k)](https://github.com/gruns/icecream) - Inspect variables, expressions, and program execution with a single, simple function call.
*   Profiler
    *   [profiling.sampling](https://docs.python.org/3/library/profiling.sampling.html) - (Python standard library) A sampling profiler that attaches to running programs, for Python 3.15+.
    *   [py-spy (⭐16k)](https://github.com/benfred/py-spy) - A sampling profiler for Python programs. Written in Rust.
    *   [pyinstrument (⭐8k)](https://github.com/joerick/pyinstrument) - A statistical wall-clock profiler with low overhead and readable call-tree output.
    *   [memray (⭐15k)](https://github.com/bloomberg/memray) - Tracks memory allocations in Python code, native extensions, and the interpreter itself.
    *   [scalene (⭐14k)](https://github.com/plasma-umass/scalene) - A high-performance, high-precision CPU, GPU, and memory profiler for Python.
*   Web Framework Toolbars
    *   [django-debug-toolbar (⭐8.4k)](https://github.com/django-commons/django-debug-toolbar) - Display various debug information for Django.
    *   [django-silk (⭐5k)](https://github.com/django-commons/django-silk) - Live profiling and inspection of HTTP requests and database queries for Django.
    *   [flask-debugtoolbar (⭐976)](https://github.com/pallets-eco/flask-debugtoolbar) - A port of the django-debug-toolbar to Flask.

### Build Tools

*Task runners and software build tools. If you're looking for Python packaging/build tools, see [Package Management](#package-management).*

*   Task Runners
    *   [invoke (⭐4.8k)](https://github.com/pyinvoke/invoke) - Runs shell commands and organizes Python functions into command-line tasks.
    *   [poethepoet (⭐2.1k)](https://github.com/nat-n/poethepoet) - A task runner that defines tasks in pyproject.toml and works with poetry or uv.
    *   [rust-just (⭐37k)](https://github.com/casey/just) - A command runner that keeps a project's commands in a justfile.
    *   [doit (⭐2.1k)](https://github.com/pydoit/doit) - A task runner that skips tasks whose inputs haven't changed.
*   Build Systems
    *   [meson (⭐6.7k)](https://github.com/mesonbuild/meson) - A build system for compiled code, including Python extensions through meson-python.
    *   [scons (⭐2.5k)](https://github.com/SCons/scons) - A cross-platform substitute for Make, with build files written in Python.

### Documentation

*Libraries for generating project documentation. Also see [Static Site Generators](#static-site-generators).*

*   Site Generators
    *   [sphinx (⭐8.1k)](https://github.com/sphinx-doc/sphinx) - A Python documentation generator.
        *   [awesome-sphinxdoc (⭐981)](https://github.com/ygzgxyz/awesome-sphinxdoc)
    *   [zensical (⭐6.4k)](https://github.com/zensical/zensical) - A static site generator for documentation, from the Material for MkDocs team.
    *   [mkdocs-material (⭐28k)](https://github.com/squidfunk/mkdocs-material) - A documentation framework and Material Design theme built on MkDocs.
*   API Reference
    *   [pdoc (⭐2.5k)](https://github.com/mitmproxy/pdoc) - Auto-generates API documentation for Python projects.
*   Diagrams
    *   [diagrams (⭐43k)](https://github.com/mingrammer/diagrams) - Diagrams as code for prototyping cloud system architectures.

**DevOps**

### DevOps Tools

*Software and libraries for DevOps.*

*   Cloud Providers
    *   [boto3 (⭐9.9k)](https://github.com/boto/boto3) - Python interface to Amazon Web Services.
    *   [awscli (⭐17k)](https://github.com/aws/aws-cli) - Universal Command Line Interface for Amazon Web Services; the PyPI package is v1, in maintenance mode, while v2 ships as AWS's bundled installer.
    *   [azure-sdk-for-python (⭐5.6k)](https://github.com/Azure/azure-sdk-for-python) - Microsoft Azure SDK for Python, published as per-service packages.
    *   [google-cloud-python (⭐5.4k)](https://github.com/googleapis/google-cloud-python) - Google Cloud client libraries for Python, published as per-service packages.
*   Configuration Management
    *   [ansible (⭐72k)](https://github.com/ansible/ansible) - A radically simple IT automation platform.
    *   [cloud-init (⭐3.9k)](https://github.com/canonical/cloud-init) - A multi-distribution package that handles early initialization of a cloud instance.
    *   [pyinfra (⭐6.2k)](https://github.com/pyinfra-dev/pyinfra) - Turns Python code into shell commands and runs them on your servers.
    *   [salt (⭐16k)](https://github.com/saltstack/salt) - Infrastructure automation and management system.
*   Deployment
    *   [fabric (⭐16k)](https://github.com/fabric/fabric) - A simple, Pythonic tool for remote execution and deployment.
    *   [chalice (⭐11k)](https://github.com/aws/chalice) - A Python serverless microframework for AWS.
*   Monitoring
    *   [opentelemetry-sdk (⭐2.8k)](https://github.com/open-telemetry/opentelemetry-python) - Collect and export traces, metrics, and logs from Python applications.
    *   [prometheus-client (⭐4.4k)](https://github.com/prometheus/client_python) - The official Prometheus client, for exposing metrics from Python applications.
    *   [sentry-sdk (⭐2.2k)](https://github.com/getsentry/sentry-python) - Sentry SDK for Python.
    *   [flower (⭐7.2k)](https://github.com/mher/flower) - A real-time monitor and web admin for Celery task queues.
*   Processes
    *   [psutil (⭐11k)](https://github.com/giampaolo/psutil) - A cross-platform process and system utilities module.
    *   [supervisor (⭐9.2k)](https://github.com/Supervisor/supervisor) - Supervisor process control system for UNIX.
    *   [sh (⭐7.2k)](https://github.com/amoffat/sh) - A full-fledged subprocess replacement for Python.
*   Backup
    *   [borgbackup (⭐14k)](https://github.com/borgbackup/borg) - A deduplicating archiver with compression and encryption.

### Distributed Computing

*Frameworks and libraries for distributed computing.*

*   [pyspark (⭐45k)](https://github.com/apache/spark) - [Apache Spark](https://spark.apache.org/) Python API.
*   [dask (⭐14k)](https://github.com/dask/dask) - A flexible parallel computing library for analytic computing.
*   [ray (⭐45k)](https://github.com/ray-project/ray) - A unified framework for scaling AI and Python applications.
*   [joblib (⭐4.4k)](https://github.com/joblib/joblib) - Parallel computing and disk-based caching for Python functions.
*   [mpi4py (⭐937)](https://github.com/mpi4py/mpi4py) - Python bindings for MPI.

### Task Queues

*Libraries for working with task queues. Also see [Job Schedulers](#job-schedulers).*

*   [celery (⭐29k)](https://github.com/celery/celery) - An asynchronous task queue/job queue based on distributed message passing.
*   [rq (⭐11k)](https://github.com/rq/rq) - Simple job queues for Python.
*   [dramatiq (⭐5.3k)](https://github.com/Bogdanp/dramatiq) - A fast and reliable background task processing library for Python 3.
*   [huey (⭐6.1k)](https://github.com/coleifer/huey) - A little task queue with multi-process, multi-thread, or greenlet workers.
*   [taskiq (⭐2.4k)](https://github.com/taskiq-python/taskiq) - Distributed task queue with native asyncio support and pluggable brokers.

### Messaging

*Libraries for working with message brokers and event streaming.*

*   [confluent-kafka (⭐531)](https://github.com/confluentinc/confluent-kafka-python) - Confluent's Python client for Apache Kafka, built on librdkafka.
*   [pika (⭐3.9k)](https://github.com/pika/pika) - Pure-Python RabbitMQ/AMQP 0-9-1 client library.
*   [paho-mqtt (⭐2.4k)](https://github.com/eclipse-paho/paho.mqtt.python) - The Eclipse Paho MQTT client for Python.
*   [faststream (⭐5.4k)](https://github.com/ag2ai/faststream) - A framework for building async services over Kafka, RabbitMQ, NATS, MQTT, and Redis.

### Job Schedulers

*Libraries for scheduling jobs. Also see [Task Queues](#task-queues).*

*   Task Scheduling
    *   [apscheduler (⭐7.8k)](https://github.com/agronholm/apscheduler) - A light but powerful in-process task scheduler that lets you schedule functions.
    *   [schedule (⭐12k)](https://github.com/dbader/schedule) - Python job scheduling for humans.
*   Workflow Orchestration
    *   [temporalio (⭐1.3k)](https://github.com/temporalio/sdk-python) - Temporal SDK for durable, fault-tolerant workflows that survive crashes and retries.
    *   [dagster (⭐17k)](https://github.com/dagster-io/dagster) - An orchestration platform for the development, production, and observation of data assets.
    *   [apache-airflow (⭐48k)](https://github.com/apache/airflow) - Airflow is a platform to programmatically author, schedule and monitor workflows.
    *   [prefect (⭐24k)](https://github.com/PrefectHQ/prefect) - A modern workflow orchestration framework that makes it easy to build, schedule and monitor robust data pipelines.

### Logging

*Libraries for generating and working with logs.*

*   [logging](https://docs.python.org/3/library/logging.html) - (Python standard library) Logging facility for Python.
*   [structlog (⭐5k)](https://github.com/hynek/structlog) - Structured logging made easy.
*   [loguru (⭐24k)](https://github.com/Delgan/loguru) - A library that aims to bring enjoyable logging to Python.
*   [logfire (⭐4.6k)](https://github.com/pydantic/logfire) - The observability platform for Python, from the makers of Pydantic.

### Network Virtualization

*Tools and libraries for packet manipulation and network device automation.*

*   [scapy (⭐13k)](https://github.com/secdev/scapy) - A brilliant packet manipulation library.
*   [netmiko (⭐4.4k)](https://github.com/ktbyers/netmiko) - Multi-vendor library to simplify CLI connections to network devices.
*   [napalm (⭐2.5k)](https://github.com/napalm-automation/napalm) - Cross-vendor API to manipulate network devices.

**CLI & GUI**

### CLI Development

*Libraries for building command-line applications. Also see [CLI Tools](#cli-tools).*

*   Argument Parsing
    *   [argparse](https://docs.python.org/3/library/argparse.html) - (Python standard library) Command-line option and argument parsing.
    *   [click (⭐18k)](https://github.com/pallets/click) - A package for creating beautiful command-line interfaces in a composable way.
    *   [typer (⭐21k)](https://github.com/fastapi/typer) - Modern CLI framework that uses Python type hints. Built on Click.
    *   [cyclopts (⭐1.3k)](https://github.com/BrianPugh/cyclopts) - Build CLIs from type-hinted functions, with docstring-based help.
*   Terminal Rendering
    *   [rich (⭐58k)](https://github.com/Textualize/rich) - Python library for rich text and beautiful formatting in the terminal. Also provides a great `RichHandler` log handler.
    *   [tqdm (⭐31k)](https://github.com/tqdm/tqdm) - Fast, extensible progress bar for loops and CLI.
    *   [colorama (⭐3.8k)](https://github.com/tartley/colorama) - Cross-platform colored terminal text.
    *   [pyfiglet (⭐1.6k)](https://github.com/pwaller/pyfiglet) - An implementation of figlet written in Python.
    *   [alive-progress (⭐6.3k)](https://github.com/rsalmei/alive-progress) - A new kind of progress bar, with real-time throughput, ETA and very cool animations.
*   TUI Frameworks
    *   [textual (⭐38k)](https://github.com/Textualize/textual) - A framework for building interactive user interfaces that run in the terminal and the browser.
    *   [prompt\_toolkit (⭐11k)](https://github.com/prompt-toolkit/python-prompt-toolkit) - A library for building powerful interactive command lines.
    *   [urwid (⭐3k)](https://github.com/urwid/urwid) - A library for creating terminal GUI applications with strong support for widgets, events, rich colors, etc.
    *   [asciimatics (⭐4.3k)](https://github.com/peterbrittain/asciimatics) - A package to create full-screen text UIs (from interactive forms to ASCII animations).

### CLI Tools

*Useful CLI-based tools. Also see [CLI Development](#cli-development).*

*   Database CLIs
    *   [pgcli (⭐13k)](https://github.com/dbcli/pgcli) - PostgreSQL CLI with autocompletion and syntax highlighting.
    *   [mycli (⭐12k)](https://github.com/dbcli/mycli) - MySQL CLI with autocompletion and syntax highlighting.
    *   [litecli (⭐3.3k)](https://github.com/dbcli/litecli) - SQLite CLI with autocompletion and syntax highlighting.
    *   [iredis (⭐2.8k)](https://github.com/laixintao/iredis) - Redis CLI with autocompletion and syntax highlighting.
*   Downloaders
    *   [yt-dlp (⭐217k)](https://github.com/yt-dlp/yt-dlp) - A command-line video downloader for YouTube and other sites, a fork of youtube-dl.
*   HTTP Clients
    *   [httpie (⭐39k)](https://github.com/httpie/cli) - A command-line HTTP client, a user-friendly cURL replacement.
*   Project Scaffolding
    *   [cookiecutter (⭐25k)](https://github.com/cookiecutter/cookiecutter) - A command-line utility that creates projects from cookiecutters (project templates).
    *   [copier (⭐3.8k)](https://github.com/copier-org/copier) - A library and command-line utility for rendering project templates.
*   Shells
    *   [xonsh (⭐9.7k)](https://github.com/xonsh/xonsh) - A Python-powered shell. Full-featured and cross-platform.
*   Terminal Workflow
    *   [tmuxp (⭐4.6k)](https://github.com/tmux-python/tmuxp) - A [tmux (⭐51k)](https://github.com/tmux/tmux) session manager.

### GUI Development

*Libraries for working with graphical user interface applications.*

*   Desktop
    *   [PyGObject (⭐161)](https://github.com/GNOME/pygobject) - Python bindings for GLib/GObject/GIO/GTK.
    *   [dearpygui (⭐16k)](https://github.com/hoffstadt/DearPyGui) - A simple GPU-accelerated Python GUI framework.
    *   [Kivy (⭐19k)](https://github.com/kivy/kivy) - An open-source cross-platform GUI framework for desktop, mobile, and embedded devices.
    *   [wxPython (⭐2.6k)](https://github.com/wxWidgets/Phoenix) - A cross-platform GUI toolkit that wraps the wxWidgets C++ library.
    *   [toga (⭐5.4k)](https://github.com/beeware/toga) - A Python-native, OS-native GUI toolkit.
*   Qt
    *   [PySide6 (⭐138)](https://github.com/pyside/pyside-setup) - Qt for Python offers the official Python bindings for [Qt](https://www.qt.io/), largely API-compatible with PyQt6 but with different licensing.
    *   [PyQt6](https://www.riverbankcomputing.com/static/Docs/PyQt6/) - Python bindings for the [Qt](https://www.qt.io/) cross-platform application and UI framework.
*   Tkinter
    *   [tkinter](https://docs.python.org/3/library/tkinter.html) - (Python standard library) The standard Python interface to the Tcl/Tk GUI toolkit.
    *   [customtkinter (⭐14k)](https://github.com/tomschimansky/customtkinter) - A modern and customizable Python UI library based on Tkinter.
*   Web-based
    *   [pywebview (⭐6.2k)](https://github.com/r0x0r/pywebview) - A lightweight cross-platform native wrapper around a webview component.
    *   [nicegui (⭐16k)](https://github.com/zauberzeug/nicegui) - An easy-to-use, Python-based UI framework, which shows up in your web browser.
    *   [flet (⭐18k)](https://github.com/flet-dev/flet) - Cross-platform GUI framework for building modern apps in pure Python.

**Text & Documents**

### Text Processing

*Libraries for parsing and manipulating plain text, and for comparing text or Python objects.*

*   Diffs
    *   [difflib](https://docs.python.org/3/library/difflib.html) - (Python standard library) Helpers for computing deltas.
    *   [deepdiff (⭐2.5k)](https://github.com/qlustered/deepdiff) - Finds differences between nested Python objects, such as dicts and lists.
*   Encoding and Unicode
    *   [charset-normalizer (⭐814)](https://github.com/jawah/charset_normalizer) - Universal character encoding detector, and a dependency of requests.
    *   [chardet (⭐2.7k)](https://github.com/chardet/chardet) - Python character encoding detector.
    *   [ftfy (⭐4.1k)](https://github.com/rspeer/python-ftfy) - Makes Unicode text less broken and more consistent automagically.
*   Fuzzy Matching
    *   [rapidfuzz (⭐4.3k)](https://github.com/rapidfuzz/RapidFuzz) - Rapid fuzzy string matching using various string metrics, with a C++ core.
*   Internationalization
    *   [babel (⭐1.5k)](https://github.com/python-babel/babel) - An internationalization library for Python.
*   Parser
    *   [pygments (⭐2.2k)](https://github.com/pygments/pygments) - A generic syntax highlighter.
    *   [pyparsing (⭐2.5k)](https://github.com/pyparsing/pyparsing) - A Python library for creating PEG parsers.
    *   [sqlglot (⭐9.9k)](https://github.com/tobymao/sqlglot) - A no-dependency SQL parser, transpiler, optimizer, and engine.
    *   [lark (⭐6.1k)](https://github.com/lark-parser/lark) - A parsing toolkit for context-free grammars.
    *   [phonenumbers (⭐3.8k)](https://github.com/daviddrysdale/python-phonenumbers) - Parsing, formatting, storing and validating international phone numbers.
*   Transliteration and Slugs
    *   [python-slugify (⭐1.6k)](https://github.com/un33k/python-slugify) - A Python slugify library that translates unicode to ASCII.
    *   [unidecode (⭐609)](https://github.com/avian2/unidecode) - ASCII transliterations of Unicode text.
*   Unique identifiers
    *   [shortuuid (⭐2.2k)](https://github.com/skorokithakis/shortuuid) - A generator library for concise, unambiguous and URL-safe UUIDs.

### HTML Manipulation

*Libraries for working with HTML and XML. Also see [Web Scraping](#web-scraping).*

*   [lxml (⭐3.1k)](https://github.com/lxml/lxml) - A very fast, easy-to-use and versatile library for handling HTML and XML.
*   [beautifulsoup4](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) - Providing Pythonic idioms for iterating, searching, and modifying HTML or XML.
*   [xmltodict (⭐5.8k)](https://github.com/martinblech/xmltodict) - Makes working with XML feel like working with JSON.
*   [markupsafe (⭐706)](https://github.com/pallets/markupsafe) - Safely adds untrusted strings to HTML/XML markup.
*   [justhtml (⭐1.2k)](https://github.com/EmilStenstrom/justhtml) - A pure Python HTML5 parser that sanitizes untrusted HTML by default.

### File Format Processing

*Libraries for parsing and manipulating specific file formats.*

*   Binary Formats
    *   [pyelftools (⭐2.3k)](https://github.com/eliben/pyelftools) - Parsing and analyzing ELF files and DWARF debugging information.
*   File Conversion
    *   [markitdown (⭐203k)](https://github.com/microsoft/markitdown) - Python tool for converting files and office documents to Markdown.
    *   [pypandoc (⭐1.2k)](https://github.com/JessicaTegner/pypandoc) - A thin wrapper for pandoc, the universal document converter.
    *   [docling (⭐72k)](https://github.com/docling-project/docling) - Library for converting documents into structured data.
*   Excel
    *   [openpyxl](https://openpyxl.readthedocs.io/en/stable/) - A library for reading and writing Excel 2010 xlsx/xlsm/xltx/xltm files.
    *   [xlsxwriter (⭐4k)](https://github.com/jmcnamara/XlsxWriter) - A Python module for creating Excel .xlsx files.
*   Word
    *   [python-docx (⭐5.8k)](https://github.com/python-openxml/python-docx) - Creates, reads, and updates Microsoft Word (.docx) files.
*   PowerPoint
    *   [python-pptx (⭐3.6k)](https://github.com/scanny/python-pptx) - Python library for creating and updating PowerPoint (.pptx) files.
*   PDF
    *   [pypdf (⭐10k)](https://github.com/py-pdf/pypdf) - A library capable of splitting, merging, cropping, and transforming PDF pages.
    *   [pymupdf (⭐11k)](https://github.com/pymupdf/PyMuPDF) - A fast MuPDF-based library for extracting, rendering, and editing PDFs and other documents.
    *   [reportlab](https://docs.reportlab.com/) - An open-source library for generating PDFs and graphics.
    *   [pdfminer.six (⭐7.1k)](https://github.com/pdfminer/pdfminer.six) - A community-maintained fork of PDFMiner for extracting information from PDF documents.
*   HTML-to-PDF
    *   [weasyprint (⭐9.9k)](https://github.com/Kozea/WeasyPrint) - A visual rendering engine for HTML and CSS that can export to PDF.
*   Markdown
    *   [markdown-it-py (⭐1.4k)](https://github.com/executablebooks/markdown-it-py) - Markdown parser with 100% CommonMark support, extensions, and syntax plugins.
    *   [markdown (⭐4.3k)](https://github.com/Python-Markdown/markdown) - A Python implementation of John Gruber's Markdown.
    *   [mistune (⭐3.1k)](https://github.com/lepture/mistune) - A fast yet powerful Python Markdown parser with renderers and plugins.
*   Data Formats
    *   [tomllib](https://docs.python.org/3/library/tomllib.html) - (Python standard library) Parse TOML files.
    *   [pyyaml (⭐3k)](https://github.com/yaml/pyyaml) - A full-featured YAML framework for Python.
    *   [tablib (⭐4.8k)](https://github.com/jazzband/tablib) - A module for tabular datasets in XLS, CSV, JSON, YAML.

### File Manipulation

*Libraries for file manipulation.*

*   Paths and File Watching
    *   [pathlib](https://docs.python.org/3/library/pathlib.html) - (Python standard library) A cross-platform, object-oriented path library.
    *   [watchfiles (⭐2.6k)](https://github.com/samuelcolvin/watchfiles) - Simple, modern and fast file watching and code reload in Python.
    *   [watchdog (⭐7.5k)](https://github.com/gorakhargosh/watchdog) - API and shell utilities to monitor file system events.
*   File Type Detection
    *   [mimetypes](https://docs.python.org/3/library/mimetypes.html) - (Python standard library) Map filenames to MIME types.
    *   [python-magic (⭐2.9k)](https://github.com/ahupp/python-magic) - A Python interface to the libmagic file type identification library.
    *   [magika (⭐19k)](https://github.com/google/magika) - Detects file content types with a deep-learning model.
*   Remote Files
    *   [fsspec (⭐1.4k)](https://github.com/fsspec/filesystem_spec) - A unified filesystem interface for local, cloud, and remote storage.
    *   [smart-open (⭐3.5k)](https://github.com/piskvorky/smart_open) - Stream files from S3, GCS, Azure, HDFS, and HTTP as a drop-in replacement for open().
*   Compression
    *   [compression.zstd](https://docs.python.org/3/library/compression.zstd.html) - (Python standard library) Compress and decompress data in the Zstandard format.
    *   [gzip](https://docs.python.org/3/library/gzip.html) - (Python standard library) Read and write gzip-compressed files and data.
    *   [zstandard (⭐652)](https://github.com/indygreg/python-zstandard) - Python bindings to the Zstandard (zstd) compression library.
    *   [brotli (⭐15k)](https://github.com/google/brotli) - Python bindings for Google's Brotli compression library.
    *   [lz4 (⭐305)](https://github.com/python-lz4/python-lz4) - Python bindings for the LZ4 fast compression library.
*   Archives
    *   [tarfile](https://docs.python.org/3/library/tarfile.html) - (Python standard library) Read and write tar archives, including gzip, bz2, lzma, and zstd compressed ones.
    *   [zipfile](https://docs.python.org/3/library/zipfile.html) - (Python standard library) Read and write ZIP archives.
    *   [py7zr (⭐562)](https://github.com/miurahr/py7zr) - A pure-Python library for reading and writing 7-Zip archives.
    *   [pyzipper (⭐147)](https://github.com/danifus/pyzipper) - Read and write AES-encrypted ZIP files ([zipfile](https://docs.python.org/3/library/zipfile.html) fork).
    *   [rarfile (⭐270)](https://github.com/markokr/rarfile) - A RAR archive reader with a zipfile-like API.

**Media**

### Image Processing

*Libraries for manipulating images. Also see [Computer Vision](#computer-vision).*

*   General
    *   [pillow (⭐14k)](https://github.com/python-pillow/Pillow) - Pillow is the friendly [PIL](https://pillow.readthedocs.io/en/stable/about.html) fork.
    *   [scikit-image (⭐6.6k)](https://github.com/scikit-image/scikit-image) - A Python library for (scientific) image processing.
    *   [rembg (⭐26k)](https://github.com/danielgatis/rembg) - A tool to remove image backgrounds.
    *   [wand (⭐1.5k)](https://github.com/emcconville/wand) - Python bindings for [MagickWand](https://imagemagick.org/magick-wand/), C API for ImageMagick.
    *   [pyvips (⭐817)](https://github.com/libvips/pyvips) - A binding for libvips, a fast image processing library with low memory needs.
*   Barcodes and QR Codes
    *   [qrcode (⭐5k)](https://github.com/lincolnloop/python-qrcode) - A pure Python QR Code generator.
    *   [python-barcode (⭐655)](https://github.com/WhyNotHugo/python-barcode) - Create barcodes in Python with no extra dependencies.
*   Image Serving
    *   [thumbor (⭐11k)](https://github.com/thumbor/thumbor) - A smart imaging service. It enables on-demand crop, resizing and flipping of images.

### Audio & Video Processing

*Libraries for manipulating audio, video, and their metadata.*

*   Audio
    *   [soundfile (⭐880)](https://github.com/bastibe/python-soundfile) - An audio library for reading and writing sound files, based on libsndfile, CFFI, and NumPy.
    *   [librosa (⭐10k)](https://github.com/librosa/librosa) - Python library for audio and music analysis.
    *   [pydub (⭐9.8k)](https://github.com/jiaaro/pydub) - Manipulate audio with a simple and easy, high-level interface.
*   Video
    *   [av (⭐3.4k)](https://github.com/PyAV-Org/PyAV) - Pythonic bindings for FFmpeg's libraries.
    *   [moviepy (⭐15k)](https://github.com/Zulko/moviepy) - A module for script-based movie editing with many formats, including animated GIFs.
*   Metadata
    *   [mutagen (⭐2k)](https://github.com/quodlibet/mutagen) - A Python module to handle audio metadata.
    *   [tinytag (⭐842)](https://github.com/tinytag/tinytag) - A library for reading audio file metadata of MP3, MP4, WAV, OGG, FLAC, WMA, and AIFF files.
    *   [beets (⭐16k)](https://github.com/beetbox/beets) - A music library manager and [MusicBrainz](https://musicbrainz.org/) tagger.

### Game Development

*Awesome game development libraries.*

*   3D Engines
    *   [panda3d (⭐5.3k)](https://github.com/panda3d/panda3d) - 3D game engine developed jointly by Disney and contributors from around the world.
*   Game Frameworks
    *   [pyglet (⭐2.2k)](https://github.com/pyglet/pyglet) - A cross-platform windowing and multimedia library for Python.
    *   [pygame-ce (⭐1.7k)](https://github.com/pygame-community/pygame-ce) - An actively developed drop-in replacement with new features and performance improvements ([pygame (⭐9k)](https://github.com/pygame/pygame) fork).
    *   [pygame (⭐9k)](https://github.com/pygame/pygame) - Pygame is a set of Python modules designed for writing games.
    *   [arcade (⭐2.1k)](https://github.com/pythonarcade/arcade) - An easy-to-use library for creating 2D arcade games.
    *   [pyxel (⭐19k)](https://github.com/kitao/pyxel) - Retro game engine with built-in pixel art, tilemap, sound and music editors.
*   Visual Novels
    *   [renpy (⭐7.2k)](https://github.com/renpy/renpy) - A visual novel engine.

**Python Language**

### Implementations

*Implementations of Python.*

*   [cpython (⭐77k)](https://github.com/python/cpython) - Default, most widely used implementation of the Python programming language written in C.
*   [micropython (⭐22k)](https://github.com/micropython/micropython) - A lean and efficient Python implementation for microcontrollers and constrained systems.
*   [pypy (⭐1.8k)](https://github.com/pypy/pypy) - A very fast and compliant implementation of the Python language.
*   [Cython (⭐11k)](https://github.com/cython/cython) - Optimizing static compiler for Python.
*   [pyodide (⭐15k)](https://github.com/pyodide/pyodide) - Python distribution for the browser and Node.js based on WebAssembly.

### C and C++ Bindings

*Libraries for calling C and C++ code from Python. Also see Cython in [Implementations](#implementations).*

*   [ctypes](https://docs.python.org/3/library/ctypes.html) - (Python standard library) Calls functions in C shared libraries.
*   [cffi (⭐298)](https://github.com/python-cffi/cffi) - Calls C libraries from Python using C-like declarations.
*   [pybind11 (⭐18k)](https://github.com/pybind/pybind11) - A header-only library for exposing C++ code to Python.
*   [nanobind (⭐3.8k)](https://github.com/wjakob/nanobind) - C++ bindings with smaller binaries and faster builds than pybind11.

### Built-in Classes Enhancement

*Libraries for enhancing Python built-in classes.*

*   Class Boilerplate
    *   [dataclasses](https://docs.python.org/3/library/dataclasses.html) - (Python standard library) Adds generated special methods such as `__init__()` and `__repr__()` to your classes.
    *   [attrs (⭐5.9k)](https://github.com/python-attrs/attrs) - Writes `__init__`, `__eq__`, `__repr__`, and other boilerplate methods for your classes.
*   Mappings
    *   [python-box (⭐2.8k)](https://github.com/cdgriffith/Box) - Python dictionaries with advanced dot-notation access.
    *   [bidict (⭐1.6k)](https://github.com/jab/bidict) - Efficient, Pythonic bidirectional map data structures.
*   UUID
    *   [uuid-utils (⭐374)](https://github.com/aminalaee/uuid-utils) - A fast, Rust-backed drop-in replacement for Python's built-in `uuid` module.

### Functional Programming

*Functional Programming with Python.*

*   [functools](https://docs.python.org/3/library/functools.html) - (Python standard library) Higher-order functions and operations on callable objects.
*   [more-itertools (⭐4.1k)](https://github.com/more-itertools/more-itertools) - More routines for operating on iterables, beyond `itertools`.
*   [toolz (⭐5.2k)](https://github.com/pytoolz/toolz) - A collection of functional utilities for iterators, functions, and dictionaries. Also available as [cytoolz (⭐1.1k)](https://github.com/pytoolz/cytoolz) for Cython-accelerated performance.
*   [funcy (⭐3.5k)](https://github.com/Suor/funcy) - Fancy and practical functional tools.
*   [returns (⭐4.4k)](https://github.com/dry-python/returns) - A set of type-safe monads, transformers, and composition utilities.

### Asynchronous Programming

*Libraries for asynchronous, concurrent and parallel execution. Also see [awesome-asyncio (⭐5.2k)](https://github.com/timofurrer/awesome-asyncio).*

*   Async I/O
    *   [asyncio](https://docs.python.org/3/library/asyncio.html) - (Python standard library) Asynchronous I/O, event loop, coroutines and tasks.
        *   [awesome-asyncio (⭐5.2k)](https://github.com/timofurrer/awesome-asyncio)
    *   [anyio (⭐2.6k)](https://github.com/agronholm/anyio) - A high-level async concurrency and networking framework that works on top of asyncio or trio.
    *   [uvloop (⭐12k)](https://github.com/MagicStack/uvloop) - Ultra-fast asyncio event loop.
    *   [trio (⭐7.4k)](https://github.com/python-trio/trio) - A friendly library for async concurrency and I/O.
    *   [gevent (⭐6.4k)](https://github.com/gevent/gevent) - A coroutine-based Python networking library that uses [greenlet (⭐1.9k)](https://github.com/python-greenlet/greenlet).
    *   [Twisted (⭐6k)](https://github.com/twisted/twisted) - An event-driven networking engine.
*   Parallelism
    *   [concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html) - (Python standard library) High-level asynchronous execution of callables.
    *   [multiprocessing](https://docs.python.org/3/library/multiprocessing.html) - (Python standard library) Process-based parallelism.

### Date and Time

*Libraries for working with dates and times.*

*   [zoneinfo](https://docs.python.org/3/library/zoneinfo.html) - (Python standard library) IANA time zone support. Brings the [tz database](https://en.wikipedia.org/wiki/Tz_database) into Python.
*   [python-dateutil (⭐2.7k)](https://github.com/dateutil/dateutil) - Extensions to the standard Python [datetime](https://docs.python.org/3/library/datetime.html) module.
*   [dateparser (⭐2.9k)](https://github.com/scrapinghub/dateparser) - A Python parser for human-readable dates in over 200 language locales.
*   [pendulum (⭐6.7k)](https://github.com/python-pendulum/pendulum) - Python datetimes made easy.
*   [whenever (⭐2.4k)](https://github.com/ariebovenberg/whenever) - A modern datetime library, type-safe and DST-safe, in Rust or pure Python.

**Python Toolchain**

### Environment Management

*Libraries for Python version and virtual environment management. Also see [Package Management](#package-management).*

*   [virtualenv (⭐5.1k)](https://github.com/pypa/virtualenv) - A tool to create isolated Python environments.
*   [uv (⭐94k)](https://github.com/astral-sh/uv) - An extremely fast Python version, package and project manager, written in Rust.
*   [pyenv (⭐45k)](https://github.com/pyenv/pyenv) - Simple Python version management.
*   [mise (⭐37k)](https://github.com/jdx/mise) - A polyglot tool version manager that installs Python versions and can read .python-version files.

### Package Management

*Libraries for package and dependency management. Also see [Environment Management](#environment-management).*

*   Package Managers
    *   [pip (⭐10k)](https://github.com/pypa/pip) - The package installer for Python.
    *   [uv (⭐94k)](https://github.com/astral-sh/uv) - An extremely fast Python version, package and project manager, written in Rust.
    *   [poetry (⭐34k)](https://github.com/python-poetry/poetry) - Python dependency management and packaging made easy.
    *   [hatch (⭐7.3k)](https://github.com/pypa/hatch) - Modern, extensible Python project manager for environments, builds, and publishing.
    *   [pipx (⭐13k)](https://github.com/pypa/pipx) - Install and run Python applications in isolated environments. Like `npx` in Node.js.
    *   [conda (⭐7.6k)](https://github.com/conda/conda) - Cross-platform, Python-agnostic binary package manager.
*   Build Backends
    *   [setuptools (⭐2.9k)](https://github.com/pypa/setuptools) - The historical and still most widely used pyproject build backend.
    *   [hatchling (⭐7.3k)](https://github.com/pypa/hatch) - Modern, extensible build backend from the hatch project.
    *   [poetry-core (⭐483)](https://github.com/python-poetry/poetry-core) - Poetry's PEP 517 build backend, usable without Poetry itself.
    *   [flit-core (⭐2.3k)](https://github.com/pypa/flit) - Minimal, dependency-free build backend for pure-Python packages.
    *   [uv-build (⭐94k)](https://github.com/astral-sh/uv) - uv's fast, minimal build backend for pure-Python projects.

### Package Repositories

*Local PyPI repository servers, proxies, and mirrors.*

*   [pypiserver (⭐2.1k)](https://github.com/pypiserver/pypiserver) - A minimal PyPI server for uploading and installing packages with pip.
*   [devpi (⭐1.3k)](https://github.com/devpi/devpi) - PyPI server and packaging/testing/release tool.
*   [bandersnatch (⭐563)](https://github.com/pypa/bandersnatch) - PyPI mirroring tool provided by the Python Packaging Authority (PyPA).

### Distribution

*Libraries to create packaged executables for release distribution.*

*   Executables
    *   [pyinstaller (⭐13k)](https://github.com/pyinstaller/pyinstaller) - Converts Python programs into standalone executables (cross-platform).
    *   [Nuitka (⭐15k)](https://github.com/Nuitka/Nuitka) - Compiles Python programs into high-performance standalone executables (cross-platform).
    *   [pex (⭐4.2k)](https://github.com/pex-tool/pex) - A tool for building self-contained Python executable environments (PEP 441 zipapps).
    *   [cx-Freeze (⭐1.6k)](https://github.com/marcelotduarte/cx_Freeze) - Converts Python scripts into standalone executables and installers for Windows, macOS, and Linux.
*   Obfuscation
    *   [pyarmor (⭐5.2k)](https://github.com/dashingsoft/pyarmor) - A tool used to obfuscate Python scripts, bind obfuscated scripts to a fixed machine or expire obfuscated scripts.

### Configuration Files

*Libraries for storing and parsing configuration options and secrets.*

*   General
    *   [configparser](https://docs.python.org/3/library/configparser.html) - (Python standard library) INI file parser.
    *   [python-dotenv (⭐8.9k)](https://github.com/theskumar/python-dotenv) - Reads key-value pairs from a `.env` file and sets them as environment variables.
    *   [pydantic-settings (⭐1.5k)](https://github.com/pydantic/pydantic-settings) - Settings management using Pydantic models with validation, loading from environment variables and secrets files.
    *   [hydra-core (⭐11k)](https://github.com/hydra-ecosystem/hydra) - Hydra is a framework for elegantly configuring complex applications.
    *   [dynaconf (⭐4.3k)](https://github.com/dynaconf/dynaconf) - Dynaconf is a configuration manager with plugins for Django and Flask.
*   Secret Storage
    *   [keyring (⭐1.5k)](https://github.com/jaraco/keyring) - Stores and reads passwords in the operating system's keychain.
    *   [hvac (⭐1.3k)](https://github.com/hvac/hvac) - A Python client for HashiCorp Vault.

**Security**

### Cryptography

*Libraries for cryptographic primitives and secure protocols.*

*   [cryptography (⭐7.9k)](https://github.com/pyca/cryptography) - A package designed to expose cryptographic primitives and recipes to Python developers.
*   [pynacl (⭐1.2k)](https://github.com/pyca/pynacl) - Python binding to libsodium, a fork of the Networking and Cryptography (NaCl) library.
*   [paramiko (⭐9.9k)](https://github.com/paramiko/paramiko) - The leading native Python SSHv2 protocol library.
*   [itsdangerous (⭐3.1k)](https://github.com/pallets/itsdangerous) - Safely pass trusted data to untrusted environments and back.

### Penetration Testing

*Frameworks and tools for penetration testing.*

*   [mitmproxy (⭐48k)](https://github.com/mitmproxy/mitmproxy) - An interactive TLS-capable intercepting HTTP proxy for penetration testers and software developers.
*   [impacket (⭐16k)](https://github.com/fortra/impacket) - A collection of Python classes for working with network protocols, widely used for Windows and Active Directory testing.
*   [sqlmap (⭐39k)](https://github.com/sqlmapproject/sqlmap) - Automatic SQL injection and database takeover tool.
*   [pwntools (⭐14k)](https://github.com/Gallopsled/pwntools) - A CTF framework and exploit development library.
*   [sherlock-project (⭐123k)](https://github.com/sherlock-project/sherlock) - Hunt down social media accounts by username across social networks.

### Supply Chain Security

*Tools for auditing dependencies against known vulnerabilities and scanning for leaked secrets.*

*   Dependency Audits
    *   [pip-audit (⭐1.4k)](https://github.com/pypa/pip-audit) - Audits Python environments and dependency trees for known vulnerabilities, using the Python Packaging Advisory Database or OSV.
    *   [uv-audit (⭐94k)](https://github.com/astral-sh/uv) - (part of uv) uv's [dependency vulnerability scanning](https://docs.astral.sh/uv/reference/cli/#uv-audit) backed by OSV.
*   Secret Scanning
    *   [betterleaks (⭐3.7k)](https://github.com/betterleaks/betterleaks) - Finds leaked secrets in git history, directories, and files, from the original author of gitleaks.

### Web Security

*Libraries for application-layer web security.*

*   [flask-cors (⭐935)](https://github.com/corydolphin/flask-cors) - A Flask extension for handling Cross-Origin Resource Sharing (CORS).
*   [nh3 (⭐411)](https://github.com/messense/nh3) - Python binding to the ammonia HTML sanitizer, a fast replacement for bleach.
*   [django-cors-headers (⭐5.6k)](https://github.com/adamchainz/django-cors-headers) - Handles Cross-Origin Resource Sharing (CORS) headers for Django apps.
*   [secure (⭐1.1k)](https://github.com/TypeError/secure) - HTTP security headers for Python web applications with ASGI and WSGI middleware.

**Other**

### Hardware

*Libraries for programming with hardware.*

*   [pyserial (⭐3.6k)](https://github.com/pyserial/pyserial) - Python serial port access library for Windows, macOS, Linux, and BSD.
*   [pynput (⭐2.2k)](https://github.com/moses-palmer/pynput) - A library to control and monitor input devices.
*   [bleak (⭐2.6k)](https://github.com/hbldh/bleak) - A cross-platform Bluetooth Low Energy client for Python using asyncio.
*   [jumpstarter (⭐239)](https://github.com/jumpstarter-dev/jumpstarter) - A hardware-in-the-loop testing framework with a Python client library for automated testing on real and virtual hardware.

### Microsoft Windows

*Python programming on Microsoft Windows.*

*   [pywin32 (⭐5.6k)](https://github.com/mhammond/pywin32) - Python extensions for Windows.
*   [pythonnet (⭐5.6k)](https://github.com/pythonnet/pythonnet) - Python integration with the .NET Common Language Runtime (CLR).
*   [pyenv-win (⭐7.5k)](https://github.com/pyenv-win/pyenv-win) - A Python version manager for Windows ([rbenv-win (⭐105)](https://github.com/nak1114/rbenv-win) fork).
*   [winpython (⭐2.3k)](https://github.com/winpython/winpython) - Portable Python distribution for Windows.

### Miscellaneous

*Useful libraries or tools that don't fit in the categories above.*

*   [blinker (⭐2.1k)](https://github.com/pallets-eco/blinker) - A fast Python in-process signal/event dispatching system.
*   [boltons (⭐7k)](https://github.com/mahmoud/boltons) - A set of pure-Python utilities.

## Resources

Where to discover learning resources or new Python libraries.

### Newsletters

*   [Awesome Python Newsletter](https://python.libhunt.com/newsletter)
*   [Pycoder's Weekly](https://pycoders.com/)
*   [Python Tricks](https://realpython.com/python-tricks/)
*   [Python Weekly](https://www.pythonweekly.com/)

### Podcasts

*   [Django Chat](https://djangochat.com/)
*   [PyPodcats](https://pypodcats.live)
*   [Python Bytes](https://pythonbytes.fm)
*   [Talk Python To Me](https://talkpython.fm/)
*   [The Real Python Podcast](https://realpython.com/podcasts/rpp/)

### Websites

*   [Python Developer Tooling Handbook](https://pydevtools.com/) - Comprehensive guide to modern Python developer tools covering package management, linting, type checking, testing, and more.

## Contributing

Your contributions are always welcome! Please take a look at the [contribution guidelines (⭐340k)](https://github.com/vinta/awesome-python/blob/master/CONTRIBUTING.md) first.

***

If you have any question about this opinionated list, do not hesitate to contact [@vinta](https://x.com/vinta) on X (Twitter).

