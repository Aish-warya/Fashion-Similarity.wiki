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

Red dress Query
![image](https://user-images.githubusercontent.com/11587578/93016004-8d91b180-f5db-11ea-8189-8f3a0556a1df.png)
Best First Result 
![image](https://user-images.githubusercontent.com/11587578/93013308-f6216400-f5c4-11ea-9169-fc57d4b61599.png)

Blue dress Query
![image](https://user-images.githubusercontent.com/11587578/93015837-49ea7800-f5da-11ea-9c79-29a69001569d.png)
Best First Result
![image](https://user-images.githubusercontent.com/11587578/93015858-7acaad00-f5da-11ea-9e24-e564d89e61da.png)

LBD query
![image](https://user-images.githubusercontent.com/11587578/93015961-4c999d00-f5db-11ea-8688-c9e2d4b82883.png)
Best First Result
![image](https://user-images.githubusercontent.com/11587578/93015981-66d37b00-f5db-11ea-96ea-fd006d873c76.png)

Velvet dress query
![image](https://user-images.githubusercontent.com/11587578/93017105-b8800380-f5e3-11ea-8300-ea2d92b54702.png)
Best First Result
![image](https://user-images.githubusercontent.com/11587578/93017132-dc434980-f5e3-11ea-9974-49cdd3e5f148.png)

Yellow dress query
![image](https://user-images.githubusercontent.com/11587578/93017150-0b59bb00-f5e4-11ea-92d2-8bbe43a98bd3.png)
Best First Result
![image](https://user-images.githubusercontent.com/11587578/93017159-1f052180-f5e4-11ea-906c-10e47b3d68d5.png)

Textured dress query
![image](https://user-images.githubusercontent.com/11587578/93017406-275e5c00-f5e6-11ea-8e7d-6d9fd72efc35.png)
Best First Result
![image](https://user-images.githubusercontent.com/11587578/93017399-14e42280-f5e6-11ea-9cfc-a730c9d4563b.png)

White dress query
![image](https://user-images.githubusercontent.com/11587578/93017527-1a8e3800-f5e7-11ea-823f-52032705ff40.png)
Best First Result
![image](https://user-images.githubusercontent.com/11587578/93017533-2679fa00-f5e7-11ea-9014-f21027f7ef95.png)

Same Bounded White dress query
![image](https://user-images.githubusercontent.com/11587578/93017586-8670a080-f5e7-11ea-9c9d-839a8eb6b27c.png)
Best First Result
![image](https://user-images.githubusercontent.com/11587578/93017624-d18ab380-f5e7-11ea-9bda-a105c52dc126.png)


