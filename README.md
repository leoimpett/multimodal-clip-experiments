


To do: 


- subset of laion-2b-en for image and text embeddings, into some easy to study recent CLIP model
- within this: 
    - average image-text distance, and clusters of larger or smaller image-text distances. 
    - (Can we predict distance from image or text alone?)
    - Can we find clusters of texts or images that have unusually large or small distances?
    - To compare to how dense the neighbourhood is at different points! 
    - these distances should be both to their 'own' image/caption, and to the smallest possible distance to any image/caption in the dataset. 
    - what does the histogram of distances look like, taken from an image (the average image) or a text (the average text)? 
    - is distance the same thing as precision (i.e. can a caption be very close to many images? Are texts that are far away from the closest image necessarily imprecise? etc)

# multimodal-clip-experiments
