# Going round in circles


## Hough Circles

```python
circles = cv2.HoughCircles(img,cv2.HOUGH_GRADIENT,1,40,param1=50,param2=30,minRadius=5,maxRadius=30)
circles = np.uint16(np.around(circles))
```


```python
# draw the outer circle
cv2.circle(image,(i[0],i[1]),i[2],(0,255,0),2)
# draw the center of the circle
cv2.circle(image,(i[0],i[1]),2,(0,0,255),3)
```