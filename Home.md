We recommend using an Anaconda Environment (or comparable) to setup the packages and ensure that you will only be using the needed information.
At the bottom of this document you will find a list of packages we have pip installed to run our project.

## Implementation Notes
CPU = Central Processing Unit = Processor
GPU = Graphics Processing Unit = Graphics Card


Currently, the web scraper is setup to be used on your CPU. Further implementations will use GPU for better performance and parallel operations.

At the time of writing this, the 2 machine learning models used are currently based off of PyTorch and use your GPU. However, they can be used with only your CPU if need be, although it is strongly recommended to use your GPU for runtime.

We have currently no plans to adapt our code to make use of APUs/TPUs/NPUs and the like

We currently do not support the web scraping / scanning of index funds. This will be addressed at a later date.

## How to use
1. Lets firstly determine a stock that we are interested in learning about (no index stocks at the time of writing this). E.G. AAPL (case sensitive)
2. Please Visit "uOttawa-Capstone-Project/Web Scrapper/markets_insider_scraper.py"
3. Within this document, scroll to the bottom and change the line 66 from "scrape('INTC', 3)" to "scrape('AAPL', 3)"
4.  What we've done here is change the stock we are scraping from Intel to Apple, but only 3 pages of the latest news headlines.
5. We now need to change the number of pages we want to scrape - when we were testing our models we liked to have around 3 years of news. For apple, that is somewhere around the 170 pages mark. Lets change line 66 to "scrape('AAPL', 170)".
6. After executing the code, this should take 30m-1hr depending on CPU, we should now have a .csv file generated called "AAPLsentiment.csv" which includes all of the headlines within the 170 pages scraped and a sentiment score attached to each and all of them.
7. We now need to head over to the Machine Learning Portion of the codebase - 'uOttawa-Capstone-Project/MachineLearning/Financial Data/ - If there is no file currently available, we need to create a folder named AAPL (the ticker we have chosen).
8. We then move the generated AAPLsenimtent.csv file into the 'uOttawa-Capstone-Project/MachineLearning/Financial Data/AAPL' folder we just created and change the name of the moved file to AAPLSentData.csv - this was simply to not accidentally overwrite/delete our previous data from other web scraping commands. Down the road we wish to complete this section and make it auto append new information at the right date.
9. We now move to 'uOttawa-Capstone-Project/MachineLearning/infoUpdaterV1.py' where we will be using the updateStock('AAPL') method. Please insert this at the bottom of the page and then run the document. This should have created a document called 'AAPL.csv' in the 'uOttawa-Capstone-Project/MachineLearning/Financial Data/AAPL' folder. This document is information pulled from yahoofinance as well as some calculated RSI and HMA information.
10. Still within the infoUpdaterV1 file, we want to use the line "addsentiment('AAPL)" this will fuse both previously generated documents into one named "AAPLFull.csv". This is the document we will be using for training and predictions.
11. Moving on to 'uOttawa-Capstone-Project/MachineLearning/ComboTesting.py' we will want to change the "ticker" variable at line 185, to "AAPL" (case sensitive); lines 186 to 194 are different hyperparameters we can use for model training - they each have their own explanation if you wish to read them.
12. Once we have tested the combinations we wanted and received the best combination for RMSE, we can then visit 'uOttawa-Capstone-Project/MachineLearning/Visualization.py', enter that combination into the lines 59 to 66 and generate a graphical representation.
> I am aware that sometimes we are unable to reproduce the exact same RMSE, I will be working to fix this

## Contributions
### Nicholas Turbide 
- Machine Learning development and testing  -  +100h
- Hyperparameter testing and automation  - +20h
- Graphical Representation  -  +10h
- IBKR Link (iced atm)  -  +5h

### Jean-Gabriel de Montigny
- Web scraper
- sentiment score analysis
- portfolio management 


## Package & Version
* beautifulsoup4          4.12.3
* Bottleneck              1.3.7
* Brotli                  1.0.9
* certifi                 2024.8.30
* charset-normalizer      3.3.2
* colorama                0.4.6
* contourpy               1.2.0
* cycler                  0.11.0
* exchange_calendars      4.5.7
* filelock                3.13.1
* fonttools               4.51.0
* frozendict              2.4.6
* fsspec                  2024.10.0
* gmpy2                   2.1.2
* html5lib                1.1
* huggingface-hub         0.26.3
* idna                    3.7
* Jinja2                  3.1.4
* joblib                  1.4.2
* kiwisolver              1.4.4
* korean-lunar-calendar   0.3.1
* lxml                    5.3.0
* MarkupSafe              2.1.3
* matplotlib              3.8.4
* mkl_fft                 1.3.11
* mkl_random              1.2.8
* mkl-service             2.4.0
* mpmath                  1.3.0
* multitasking            0.0.11
* networkx                3.2.1
* numexpr                 2.8.7
* numpy                   1.24.4
* packaging               24.1
* pandas                  2.2.2
* pandas_market_calendars 4.4.1
* peewee                  3.17.7
* pillow                  10.4.0
* pip                     24.2
* platformdirs            4.3.6
* ply                     3.11
* pyluach                 2.2.0
* pyparsing               3.0.9
* PyQt5                   5.15.10
* PyQt5-sip               12.13.0
* PySocks                 1.7.1
* python-dateutil         2.9.0.post0
* pytz                    2024.1
* PyYAML                  6.0.2
* regex                   2024.11.6
* requests                2.32.3
* safetensors             0.4.5
* scikit-learn            1.3.0
* scipy                   1.14.1
* seaborn                 0.13.2
* setuptools              75.1.0
* sip                     6.7.12
* six                     1.16.0
* soupsieve               2.6
* sympy                   1.13.1
* threadpoolctl           3.5.0
* tokenizers              0.20.3
* tomli                   2.0.1
* toolz                   1.0.0
* torch                   2.5.1
* torchaudio              2.5.1
* torchvision             0.20.1
* tornado                 6.4.1
* tqdm                    4.67.1
* transformers            4.46.3
* typing_extensions       4.11.0
* tzdata                  2023.3
* unicodedata2            15.1.0
* urllib3                 2.2.3
* webencodings            0.5.1
* wheel                   0.44.0
* win-inet-pton           1.1.0
* yfinance                0.2.48