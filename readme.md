# CLOUD COMPUTING LAB 2

**Name**: Abhinandan Sudharsan

**SRN**: PES1UG23MA013

## SS1

![alt text](screenshots/SS1.png)

## SS2

![alt text](screenshots/SS2.png)

## SS3

![alt text](screenshots/SS3.png)

## SS4

![alt text](screenshots/SS4.png)

## SS5

![alt text](screenshots/SS5.png)

## SS6

![alt text](screenshots/SS6.png)

## SS7

![alt text](screenshots/SS7.png)

- What was the bottleneck?
    
    The bottleneck was the 3 lines of code in both the routes which was just computationally expensive, but not helpful to the website. There was calculations performed on dummy variables which was not used at all

    ```
    # in events
    dummy = 0
    for _ in range(1500000):
        dummy += 1
    ```

    ```
    # in my-events
    waste = 0
    for i in range(3000000):
        waste += i % 3
    ```

- What change did you make?

    Just removed the redundant code from the file threby reducing the average response time drastically.

- Why did the performance improve?

    The unoptimized lines of code were using up the CPU, wasting the pc's resources which slowed down the server. It was doing complex math calculations which took time and slowed down the route's response time.
