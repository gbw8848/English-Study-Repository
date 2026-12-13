# Learning from Prediction Errors

- Date: 2026-12-13
- Video: <https://www.tiktok.com/@stephenblumpubnub/video/7366062952107035946>
- Source: DownSub TXT

<!-- created-at: 2026-12-13T23:33:59+08:00 -->
## Sentence Breakdown

- Machine learning.
- The learning part is back propagation.
- This is the part where
- you train the model to learn new things.
- And you do this to back propagation.
- The idea is that we have a whole series of matrices,
- a whole bunch of matrices.
- These matrices are in series.
- And when we want to train the model,
- the first thing we have to do is ask it a question.
- And then we see how far off it was from the answer.
- Then we take the delta from the answer.
- The delta is actually calculated through back propagation.
- That's the part of saying, how far off is the model?
- The model when you get started
- is gonna be wildly inaccurate.
- It's gonna be essentially random.
- And then you want to be able to detect
- how far off it is from the intended target.
- Say we have a word,
- and the word is like hello.
- And then we wanna say if the word is positive, negative,
- like in tone or something, right?
- And we know that ahead of time.
- We want to train the model to learn this.
- So we'll pass the hello into a tokenizer,
- which turns it into an integer.
- The integer might have an embedding,
- turning it into a series of floating point numbers.
- Now, that's your first matrix,
- that's your input matrix.
- Right?
- That part happens here at the top.
- So you still have to do this part.
- You still have to give it the prediction part first.
- We do the feed forward aspect
- and then we move forward.
- Here is the definition of the forward function.
- You can see it's actually pretty straight forward.
- We grab the inputs
- and then we do a matrix multiplication right here
- with the layer, right?
- So we've got the layer, which is the weights.
- It's called the weights here,
- but it's really just a matrix.
- And then we do multiplication with the input.
- So we did matrix multiplication here in this phase,
- which gives us an output.
- And then we just do this in a series
- for all the layers in the model
- until we get our final output target.
- So kind of looks like this.
- This is a visual diagram that shows us here what that looks like.
- So we have our inputs here,
- which are gonna be our words, right?
- Or sentence that, uh,
- gets thrown into the first layer of the matrix.
- Right?
- This is the matrix multiplication.
- Then we do another matrix multiplication,
- and another one and another one.
- And then we get our output answer.
- And this is, uh,
- the.
- What the model thinks is correct, right?
- It thinks, oh,
- this is a positive word.
- Hello is a positive word.
- In that case, it would be.
- It would be correct.
- But how positive is it?
- Right?
- It might.
- It might think that it's a little bit positive,
- but the word is actually pretty positive, so.
- So we wanna detect how far off it is from our Uh,
- our thought about it, right?
- We think that that should be more of a positive word.
- So what we do is we take the output
- and we just go backwards,
- right?
- We look backwards and then we calculate the delta.
- Because we know what the actual answer is, right?
- We know that it's a positive word.
- And the AM model also thinks is positive,
- but not as positive as we think we should it should be.
- So we will then calculate, essentially the difference, right?
- How far is it off?
- And that looks the same from, uh.
- Programmatically,
- it looks basically the same.
- We just go backwards, right?
- So we have this, uh,
- invert here and invert the array,
- and it just goes backwards through the.
- Through the matrix.
- And then the gradient is the output,
- which brings us all the way back up to the input layer,
- which is the original layer.
- And then we are able to determine, essentially, corrections, right?
- Every layer will need to be corrected
- ever so slightly
- in order for us to then achieve our target output.
- This is called the optimization step.
- And we take the layer matrices, right,
- the weights, and then we slightly adjust it.
- We subtract just a little bit.
- Just a little bit.
- We take the delta,
- which is called the gradient,
- how far off that that one layer is from its intended target,
- and then we shrink it a bit.
- With a learning rate, right?
- We might Want.
- If it was 100%,
- then the model would immediately learn that the word hello
- is exactly as positive as we wanted it to be.
- Oh, but that's a problem.
- We can't do that,
- because then if we try to teach it another word,
- then it will forget hello.
- We don't want it to forget hello.
- We wanted to remember.
- So we have to slowly iterate
- with a whole bunch of words,
- a whole bunch of different, uh,
- instructions,
- and then over time, it will be able to learn all the words.
- But it's really simple.
- Look, this is like.
- This is the training part.
- We're just slightly modifying the matrices just a little bit
- by what we've Learned through back propagation.
- That back propagation just tells us the delta,
- how far off that number is.
- Maybe it's off by two.
- Right,
- it's off by two.
- So then we will make a correction by point to say,
- if we wanted the 10% learning rate

## Summary

作者用 hello 的情感判断演示模型如何给出预测、衡量偏差，再逐层调整权重。重点练习描述偏差、程度和先后顺序。

## Practice Lines

| Full Line | Cloze | Answer | 中文 |
| --- | --- | --- | --- |
| The learning part is back propagation. | The learning part is _____. | back propagation | 学习的部分就是反向传播。 |
| And then we see how far off it was from the answer. | And then we see _____ it was from the answer. | how far off | 接着我们看它离答案差多远。 |
| The model when you get started is gonna be wildly inaccurate. | The model when you get started is gonna be _____. | wildly inaccurate | 刚开始时模型会非常不准。 |
| And we know that ahead of time. | And we know that _____. | ahead of time | 我们事先就知道这一点。 |
| So we'll pass the hello into a tokenizer, which turns it into an integer. | So we'll pass the hello into a tokenizer, which _____ an integer. | turns it into | 我们把 hello 传给分词器，它将其转换为一个整数。 |
| And then we just do this in a series for all the layers in the model until we get our final output target. | And then we just do this in a series for all the layers in the model _____ we get our final output target. | until | 接着对所有层依次重复操作，直到得到最终的目标输出。 |
| How far is it off? | How far is it _____? | off | 它偏差有多大？ |
| Every layer will need to be corrected ever so slightly in order for us to then achieve our target output. | Every layer will need to be corrected _____ in order for us to then achieve our target output. | ever so slightly | 为了得到目标输出，每一层都需要极小幅度的调整。 |
| This is called the optimization step. | This is called the _____ step. | optimization | 这叫优化步骤。 |

## Useful Vocabulary

| Word / Phrase | Meaning | Note |
| --- | --- | --- |
| back propagation | 反向传播 | 常写作 backpropagation |
| how far off | 偏差多大 | off 表示偏离 |
| wildly inaccurate | 非常不准确 | wildly 表程度 |
| ahead of time | 事先 | 时间状语 |
| turns it into | 把它变成 | into 接结果 |
| until | 直到 | 引出终点 |
| off | 偏离 | 与 how far 连用 |
| ever so slightly | 非常轻微地 | ever so 加强语气 |
| optimization | 优化 | 名词作定语 |

## Review Notes

- matrix 的复数是 matrices。
- 讲者用 delta 概括偏差。技术上梯度描述损失随参数的变化，和预测误差有区别。
- 字幕最后停在 learning rate，条件句没有结束，未补写。
