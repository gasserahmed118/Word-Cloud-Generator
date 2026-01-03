       Word Cloud Generator (English & Arabic)

     📌 Project Overview
         This project is a Python-based Word Cloud Generator designed to visualize text data in a clear and expressive way.  
         It supports:
              - English word clouds
              - Arabic / Persian word clouds
              - Image-masked word clouds
              - Word frequency extraction
        The project is optimized for Jupyter Notebook, Google Colab, and local Python environments, with special attention to Arabic text rendering and shaping.

     🎯 Project Objectives
         - Generate word clouds from large text files.
         - Support English stopword filtering.
         - Create image-masked word clouds.
         - Properly render Arabic text using reshaping and normalization.
         - Extract and inspect word frequency statistics.
         - Provide a clean, modular, and reusable implementation.

      ✨ Key Features
           -  English Word Cloud generation  
           -  Arabic & Persian Word Cloud support  
           -  Masked Word Clouds using images  
           -  Arabic text reshaping and normalization  
           -  Word frequency extraction  
           -  High-resolution visual output  
           -  Notebook-friendly cell organization  

       🗂️ Project Structure
            text
            ├── README.md
            ├── wordcloud_notebook.ipynb
            ├── data/
            │   ├── ww1.txt
            │   ├── ww2.txt
            │   ├── mars.txt
            │   └── civil.txt
            ├── images/
            │   ├── 0.jpg
            │   └── TwitterLogo.jpg

      ⚙️ Installation
           1. Recommended Python Version: 
                 1. Python 3.8 – 3.10
           2. Required Libraries
                1. matplotlib
                2. wordcloud
                3. pillow (9.5.0 required)
                4. nltk
                5. numpy
                6. arabic_reshaper
                7. wordcloud-fa

        📊 Output
            1. Word clouds rendered directly inside notebooks.
            2. Masked word clouds saved as image files.
            3. Word frequency dictionary available for analysis.
            4. High-quality visualizations suitable for reports and presentations.

        🧠 Technical Notes
             1. English stopwords are sourced from NLTK.
             2. Arabic text is reshaped using arabic_reshaper.
             3. wordcloud-fa is used to ensure correct Arabic and Persian text rendering.
             4. Image masks are processed using NumPy and Pillow.        
