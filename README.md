# WebARAM Mayrig Collection Scraper

This project extracts structured metadata from the WebARAM collection:

https://webaram.com/en/thematique-musique/mayrig

It is part of **Open Data Armenia**, an initiative focused on collecting, cleaning, and publishing structured datasets related to Armenian cultural heritage worldwide.

## About the collection

The **Mayrig** collection brings together Armenian songs related to the theme of "mother" (mayrig).

It includes historical recordings and musical pieces with metadata such as:
- titles and translated titles
- performers and musicians
- musical styles and instruments
- recording formats and vinyl sides
- duration and audio playback links

## Output

The scraper generates structured datasets in:

- CSV
- JSONL

## Fields

title  
item_url  
description  
translated_title  
year  
format  
face  
editor  
styles  
musicians  
instruments  
duration  
audio_url  

## Data approach

The dataset is cleaned to include only meaningful metadata:

- removed interface elements and navigation text  
- removed repeated or decorative content  
- excluded non-informative fields  


## Usage

Install dependencies:

pip install -r requirements.txt

Run scraper:

python main.py

Generate repository documents:

python documents.py


## Rights

This repository contains **metadata only**.

All copyrights belong to their respective owners and source institutions.

This repository does not claim ownership of any original audio, recordings, images, texts, or collection materials.
