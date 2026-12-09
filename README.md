# Intangible Heritage Data Structure Study of UNESCO and the Laboratory for Integrated Archaeological Visualization and Heritage (LIAVH)
This project an exploration and comparison of the way that two different cultural heritage organizations represent and manage intangible heritage data. Specifically, this work focuses on comparing and contrasting grass roots data from LIAVH (The Laboratory for Integrated Archaeological Visualization &amp; Heritage) to that from the UNESCO Datahub API.

## Rationale Statement
Motivation to pursue this project stems from my personal experience working in grass roots cultural heritage organization. This workflow aids in the beginning of other research questions I am posing that critically analyzes the structure of institutional data, one of my main questions being the following: What can an analysis of the inner structures of data tell us about the missions of and cultural heritage practices of cultural heritage organizations? Beginning with the example of intangible heritage data for this project will open up more possible and discernible questions for the future of this work. 

My interests also lay in questioning what extractive data collection may look like structurally. This project aims to begin looking at that through the lens of intangible heritage data, and exploring the ways to map this type of qualitative data in Python. This project also became an exploration into networkx and the ways in which I was able to use it for my project.

## Workflow 
This workflow includes using both Python and OpenRefine to clean csv files relating to the intangible heritage datasets. Furthermore, it incorporates the use of pandas and networkx libraries on Python to visualize and analyze the data at hand.  

## Further Uses 
This projects poses a small sample of data to begin looking at structure and data extraction, specifically looking at intangible heritage data. This workflow could be reapplied to possibly collate other types of data between large and grass roots entities. I believe it also could be done on larger scales in an attempt to look at even larger structural inequalities. This exploratory code is meant to be applied at larger scales and in possibly more complex scenarios. This project also works as an example of how networkx can be used to visualize heritage datasets in the future.

## Files List
final-UNESCOintangible.csv: This is the finalized csv file relating to UNESCO Datahub API Intangible Heritage. Specifically, it is the dataset used in the visualizations of the data at hand.

final-LIAVHintangible-artifacts.csv: This is an in-process csv file that was used while processing and looking closer at LIAVH's intangible data in relation to artifacts. It is also the dataset that will be looked at in conjuction with the LIAVH reclassified artifacts datasets. 

final-LIAVHintangible-artifacts_reclassified.csv: This is a finalized process csv used while looking at LIAVH intangible data- it shows the ways that critical archaeology processes were used to rethink classification of intangible heritage and artifacts. It is also the dataset that will be looked at in conjuction with the LIAVH processing artifacts datasets. 

final-unescodata.ipynb: This python code focuses on cleaning and analyzing the UNESCO Datahub API Intangible Heritage datasets. 

final-liavhdata.ipynb: This python code focuses on cleaning qand analyzing LIAVH grassroots datasets.

final-networkx-LIAVH.ipynb: This notebook shows my exploration of using pandas to visualize my data, and the networks that I was able to produce because of this exploration.

final-networkx-UNESCO.ipynb: This notebook shows my exploration of using networkx (and pandas) to visualize my data, and the networks that I was able to produce because of this exploration.

Stages of UNESCO graph jpegs 1-8, LIAVH dataset visualization jpegs 1-2: These sets of images are supposed to be used in representing the process of using networkx in my project to create these graphs. 
