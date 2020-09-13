### VGG19 vectors of the dataset images are found.

VGG or by Visual Geometry Group, 19 - 16 convolution layers and 3 fully connected layers.
VGG-19 is a convolutional neural network that is 19 layers deep. You can load a pre trained version of the network trained on more than a million images from the ImageNet database .The pretrained network can classify images into 1000 object categories, such as keyboard, mouse, pencil, and many animals. As a result, the network has learned rich feature representations for a wide range of images. The network has an image input size of 224-by-224.


### Creation of pairs

Create positive and negative training pairs like -
(x_train : y_train) : : ( ( vgg19 vector of the image, product_id, cluster_id) : 1 )
(x_train : y_train) : : ( ( vgg19 vector of the image, product_id, cluster_id) : 0 )
+ve and -ve pair respectively.
1 denotes it belongs to that cluster and 0 denotes it does not.


### Train the Siamese Neural Network 
 
Siamese or Twin neural network is a ConvNet that shares weight to learn similarity. The loss function used is Contrastive loss. In contrastive loss, we take the cosine distance of vectors and treat the resulting distances as prediction probabilities. Idea is to treat distance of +ve and -ve example as output probabilities and use cross entropy loss.
 [Contrastive loss explained](https://towardsdatascience.com/contrastive-loss-explaned-159f2d4a87ec#:~:text=Contrastive%20loss%20takes%20the%20output,the%20distance%20to%20negative%20examples.)

Run your epochs and stop when the loss is not further reducing.


### Prediction

Take a query image (preferably bounded boxed), find vgg19 vector of it and pass this to the siamese ( base n/w) to get our final image embeddings.
Now take the euclidean distance of this embedding with all embeddings on the dataset and get the Top k closest results.

![image](https://user-images.githubusercontent.com/11587578/93013280-96c35400-f5c4-11ea-8511-aef777e24966.png)
Best First Result 

![image](https://user-images.githubusercontent.com/11587578/93013308-f6216400-f5c4-11ea-9169-fc57d4b61599.png)
