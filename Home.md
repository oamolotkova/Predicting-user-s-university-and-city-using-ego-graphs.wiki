Welcome to the Predicting-user-s-university-and-city-using-ego-graphs wiki!
_**Надо упомянуть, что мы прогнозируем только город и объяснить почему (типа универы мало кто отмечает и было сложно составить адекватную выборку)**_
## Заголовок
текст
## Сбор данных
Требования к данным:
* Датасет должен содержать информацию о пользователях социальной сети ВКонтакте
* Для пользователей должны быть определены связи для дальнейшей визуализации и использования в эго-графах
* Для пользователей должны быть определены дополнительные параметры, которые могут влиять на прогнозирование: пол, возраст, город, университет(?)

Для доступа к API ВКонтакте требовалась авторизация с помощью сервисного ключа доступа. Для этого был получен сервисный ключ доступа, который позволяет выполнять запросы от имени приложения без необходимости авторизации каждого пользователя отдельно.

Основные пользователи были взяты из групп НИУ ВШЭ во ВКонтакте, а именно [Пермь](https://vk.com/hsestudents) и [СПб](https://vk.com/hse_spb). Далее для этих пользователей собиралась информация по друзьям и связям, а также для пользователей выгружались параметры. Итоговые файлы с данными представлен в двух файлах: первый - с вершинами графа (пользователями), второй - со связями.

![image](https://github.com/oamolotkova/Predicting-user-s-university-and-city-using-ego-graphs/assets/94753963/c633d429-0b5f-4efd-97e3-d220ffa12dba)
![image](https://github.com/oamolotkova/Predicting-user-s-university-and-city-using-ego-graphs/assets/94753963/164ae33c-4f70-4b73-b304-7456da373e0a)

<button class="image-tag" ><img class="inner"src="/github.com/oamolotkova/Predicting-user-s-university-and-city-using-ego-graphs/assets/94753963/c633d429-0b5f-4efd-97e3-d220ffa12dba" width="85%"></button>

## Визуализация данных
текст
## Создание модели для прогнозирования
After collecting the data, we moved on to creating and training the model. To do this, the following steps were performed:
1. Loading data from a data file using pandas and saving them to the data variable.
1. Deleting the "User ID" and "Name" columns, as they do not affect the forecast of the city.
1. Filling in the missing values in the columns "Sex", "Date of Birth", "City", "University" and "Friends" with the most common values.
1. Data separation into attributes (X) and target variable (y). The attributes are represented by all columns except "City", and the target variable is the "City" column.
1. Converting categorical features to numeric ones using one-hot encoding using the pd.get_dummies() function.
1. Splitting the data into a training sample (X_train, y_train) and a test sample (X_test, y_test) using the train_test_split() function. The test sample is 20% of the original data.
1. Processing of the "Friends" variable to create ego graph features. In this code, the value in the "Friends" column is divided by commas, each element is converted into an integer and stored in the friends variable.
1.Creating an empty list of egograph_features, which will contain signs of ego graphs for each user.
For each user's friend list, the following happens:

> * From the original data set, only those records that are contained in the friends list (ego_graph) are selected.
> * The number of each city in the selected ego graph (ego_city_counts) is calculated.
> * Ego graph features are created for each city and added to the egograph_features list.
> * Creating a DataFrame egograph_df from the egograph_features list containing the attributes of ego graphs.

1. Combining the features of ego graphs with the original features of the training and test samples (X_train and X_test, respectively) using the pd.concat() function.
1. Creating and training a random forest model (RandomForestClassifier) with 100 trees and a fixed seed (random_state=42).
1. Predicting a city for a test sample (X_test) using the model's predict() method.
1. Evaluating the accuracy of the model using the accuracy_score() function, comparing the predicted values of y_pred with the actual values of y_test.
1. Displaying the accuracy of the model on the screen using the print() function.