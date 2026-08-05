

# Segmentación de la Materia Gris Profunda (DGM) usando Redes Neuronales Convolucionales 3D: aplicación a QSM

Este trabajo se basa en:
* Jose Dolz, Christian Desrosiers, Ismail Ben Ayed, *3D fully convolutional networks for subcortical segmentation in MRI: A large-scale study*, In NeuroImage, 2017
* La solución de joseabernal para iSeg2017. [Github](https://github.com/joseabernal/iSeg2017-nic_vicorob)

## Resultado actual

Aceptado para el Taller de Aprendizaje Automático del ISMRM 2018.

Algunos informes preliminares se pueden encontrar en Medium ([Parte 1](https://medium.com/@zheliu/deep-gray-matter-dgm-segmentation-using-neural-network-application-to-qsm-a0183cb3e3ae)) ([Parte 2](https://medium.com/@zheliu/deep-gray-matter-dgm-segmentation-using-3d-convolutional-neural-network-application-to-qsm-part-83c247416389))

## Aspectos destacados

* Actualización 2018-02-04:

Tamaño de kernel más grande (7, 7, 3), se añade Normalización por Lotes (Batch Normalization) y entrada de características auxiliares con información de coordenadas espaciales.

* Actualización 2018-03-28:

Se añade un envoltorio (wrapper) para la segmentación (inferencia).

## Cómo usarlo (para entrenamiento)
1. Coloca las imágenes QSM en **datasets/QSM/**
2. Coloca los mapas de coordenadas espaciales en **datasets/X/**, **datasets/Y/**, **datasets/Z/** 
3. Coloca las etiquetas de ROI segmentadas en **datasets/label/**
4. Ejecuta **segDGM_3DCNN.ipynb**

## Cómo usarlo (para segmentar nifti)
Ejemplo: `python3 segDGM_3DCNN.py -i input_filename.nii.gz -o output_label.nii.gz`

Utiliza los pesos precalculados en models/weights_optimal.h5
