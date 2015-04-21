##How to use ResponsivePDF Acrobat plugin

###Method 1 - Design content for Mobile in Acrobat

* Open the document in Acrobat
* Choose menu Responsive PDF -> Add Mobile Layout From Current Content
* Plugin will duplicate all pages from original document in collated order. Every even page is intended to be used for mobile content
* Edit content for mobile
* Choose menu Responsive PDF -> Create Responsive PDF
* Plugin will generate document by merging original and mobile content on each page and set the OCG Layers with required properties

###Method 2 - Design content for Mobile in external application

* prepare separate files for original and mobile content
* open original file in Acrobat
* Choose menu Responsive PDF -> Add Mobile Layout From File
* Plugin will insert pages from document with mobile content in collated order
* Choose menu Responsive PDF -> Create Responsive PDF
* Plugin will generate document by merging original and mobile content on each page and set the OCG Layers with required properties

##Comments
* Zoom level for mobile content is hardcoded to 40% 

##Samples:
![](https://github.com/responsivepdf/responsivepdf/blob/master/Samples/Baggit_final.pdf)