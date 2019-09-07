### Good to Know
Rendering in Java is a useful tool to draw information about your bot directly in RocketLeague, such as drawing the predicted ball path or the speed of your car.
The Renderer in Java comes in two different versions. 
The first type is the normal `Renderer` found in `rlbot.render.Renderer`. This renderer is used with your current bot that is running and also has a maximum amount of drawing operations you can perform in one frame.
The second type is the `NamedRenderer` found in `rlbot.render.NamedRenderer`. This renderer is mainly used for drawing large amounts of data on the Screen because you can divide your drawing operations into different packets and send them individually to RocketLeague.

## Rendering with the normal Renderer

First we need to create a renderer, that we can use to draw on the screen. We can retrieve a Renderer object by calling
`BotLoopRenderer.forBotLoop(Bot bot)` and then use it with the drawing operations. Let's take a look at this example code:

```java
private void draw(Bot bot){
     Renderer r = BotLoopRenderer.forBotLoop(bot);
     r.drawRectangle3d(Color.white,new Vector3(0,0,0),10,10,true);
}
```
If we call this method in our bot's [processInput](https://github.com/RLBot/RLBotJavaExample/blob/master/src/main/java/rlbotexample/SampleBot.java#L33) method like
`draw(this)` it should result in a white rectangle in the middle of the field. Something like this:
![white point](https://i.ibb.co/xCjfhrZ/20190907112238-1.jpg)

##Rendering large Amounts with NamedRenderer
For rendering large amounts we need to 