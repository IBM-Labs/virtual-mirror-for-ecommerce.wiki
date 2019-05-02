# Short title

Virtual Mirror for E-Commerce

# Long title

Integrate a Virtual mirror with an application recommending e-commerce products.

# Author

* Rahul Reddy Ravipally <raravi86@in.ibm.com>
* Muralidhar N Chavan <muralidhar.chavan@in.ibm.com>
* Manjula G Hosurmath <mhosurma@in.ibm.com>
* Balaji Kadambi <bkadambi@in.ibm.com>

# URLs

### Github repo

* [Virtual Mirror for E-Commerce](https://github.com/IBM/virtual-mirror-for-ecommerce)

# Summary

In the era of Digital Transformation, Augmented Reality is one of the interactive experience of a real-world environment. A Jewellery Store would have evolved from Local Store to Online Store but the trial of jewellery products was not possible. With the help of strong recommendation engine, mobile platform and an Augmented Reality based face tracking, A virtual Mirror can serve the purpose of not only superimposing the jewellery on customers face but also increase their sales by recommending products based on their relevance.

# Technologies

* [Python](https://en.wikipedia.org/wiki/Python_(programming_language)): An open-source interpreted high-level programming language for general-purpose programming.

* [NodeJs](https://en.wikipedia.org/wiki/Node.js): An open-source, cross-platform JavaScript run-time environment that executes JavaScript code outside of a browser.

* [Mobile Development](https://en.wikipedia.org/wiki/Ionic_(mobile_app_framework)): Integrate mobile into your development.

* [Augmented Reality](https://en.wikipedia.org/wiki/Augmented_reality): Augmented reality (AR) is a type of interactive, reality-based display environment that takes the capabilities of computer generated display, sound, text and effects to enhance the user's real-world experience.

# Description


The Internet has changed the way we live our lives in major ways and in simple ones, from how we connect with our loved ones to how we order our food. In the commerce space, consumers are more informed than ever and while online shopping is a ubiquitous thing, the data every shopper has access to at their fingertips or in their pockets has even changed the game for in-store purchases.As digital transformation grows more prominent with each passing day, e-commerce will grow bigger and better as shopping from home becomes easier and friendlier.

Shopping is not an activity anymore. Its an experience, where fashion and retailers are trying to give a more personalized experience to each customer through services like virtual mirrors.A virtual mirror can help get a good idea how a hat or a pair of spectacles or a piece of jewellery will look on a person. In this tech world every third person in the world has a smartphone and that is the reason M-commerce is flourishing. Technology is influencing every part of market and one of them is jewellery. Jewellery app with try on virtual mirror give the customers an approach through which they can feel much better.

In this code pattern, we will develop a hybrid mobile application using Mobile First Foundation integrated with recommendation system based on Watson Visual Recognition , which takes in an image of the user as input and detects his/her features(like age, gender, etc) with the help of Watson Visual Recognition model. Based on these features, the recommendation engine returns a personalized recommendation of jewellery products. The user can later try these jewellery products virtually using the virtual mirror feature.

# Flow

1. Take input from user's mobile.
2. The input is passed via Mobile First Foundation.
3. Mobile First Foundation passes the user's input to the visual recognition application.
4. The visual recognition application interacts with the Watson Visual Recognition service, which returns appropriate output.
5. The output(age and gender of user) is then send to user's mobile application.
6. The user clicks on "Get Recommendations" button.
7. Requests the recommendation engine to return appropriate recommendation based the visual recognition applications output.
8. Recommendation engine interacts with IBM Db2 to get the necessary product details for the recommended products.
9. Images of the recommended products is retrieved from Cloud Object Storage.
10. Images and details of the recommended products is retrieved by the recommendation engine.
11. Recommendation engine returns the images and details of the recommended products to the user's mobile application.
12. The user clicks on "Try on virtual mirror" feature.
13. Requests the virtual mirror application to show the selected jewellery virtually on the face.
14. Virtual mirror application opens the front camera on the user's mobile.
15. User will able to view the jewellery virtually on them.

# Instructions

> Find the detailed steps for this pattern in the [readme file](). The steps will show you how to:

1. Clone the repo
2. Setup Recommendation Engine
3. Setup Virtual Mirror
4. Setup Watson Visual Recognition
5. Setup Mobile Application

# Components and services

* [Apache Cordova](https://developer.ibm.com/components/apache-cordova/)
* [Cloud Foundry](https://developer.ibm.com/components/cloud-foundry/)
* [Ionic](https://developer.ibm.com/components/ionic/)
* [MobileFirst Foundation](https://cloud.ibm.com/catalog/services/mobile-foundation)
* [Cloud Object Storage](https://cloud.ibm.com/catalog/services/cloud-object-storage)
* [Watson Visual Recognition](https://cloud.ibm.com/catalog/services/visual-recognition)
* [IBM DB2](https://cloud.ibm.com/catalog/services/db2)

# Runtimes

* Python 3
* JavaScript
* NodeJs
* Java 1.8.0

# Related IBM Developer content


* [Recommendation system based on visual recognition](https://github.com/IBM/recommender-with-watson-visual-recognition): This is a code pattern that uses hybrid mobile application which has Mobile First Foundation integrated with recommendation system based on Watson Visual Recognition ,which takes in an image of the user as input and detects his/her features(like age, gender, etc) with the help of Watson Visual Recognition model. Based on these features, the recommendation engine returns a personalized recommendation of jewellery products. This can be extended to any other product.

# Announcement

Try-on at home is a great way to hook customers. But the shipping costs makes brands lose profit. Virtual try-on not only saves on return shipping costs. But also allow brands to help customers to find a perfect product.

Virtual try on apps have the full potential to become the next big thing in e-commerce. They relieve much of the stress of going into a store and physically try on different products. They save consumers’ time and brands’ budget, serving as a cost-effective yet convenient alternative for trying on products.Most importantly, it makes choosing products we'll love as easy as watching in the mirror. 

But the problem in present world is, Virtual try ons available on mobile are short in numbers. They are limited to one platform (iOS) and work fine only on top-level devices. What about those who are on $100 Androids?

Hence in this code pattern, we will develop a hybrid mobile application using Mobile First Foundation integrated with recommendation system based on Watson Visual Recognition , which takes in an image of the user as input and detects his/her features(like age, gender, etc) with the help of Watson Visual Recognition model. Based on these features, the recommendation engine returns a personalized recommendation of jewellery products. The user can later try these jewellery products virtually using the virtual mirror feature.
