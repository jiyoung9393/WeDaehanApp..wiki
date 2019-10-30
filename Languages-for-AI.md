
# **Golang Vs Python: Which Language Is Best for AI Programming**

Python and Golang are the most popular programming languages for AI. As a company that has worked with both—we know it can be difficult to choose the right one.

Now, it’s time to see which language, Go or Python, is better specifically for AI programming.

## 1. python

### 1.1. python 장점

(1) Extensive set of libraries

Python libraries help engineers build new algorithms (LightGBM), do model prediction (Eli5) and datasets processing (Keras), work with complex data (Scikit-Learn), and more. Not to mention Tensorflow, the most popular open source library used for many of Google’s machine learning applications.

(2) Well established community

The community and the ecosystem around Python are vibrant and active. According to GitHub annual statistics, last year the global Python community sent over 1 million of pull requests. Community contributes much into creating new libraries, updating documentation, and extending toolset.

(3) Language accessibility

Python is an accessible programming language, and it keeps gaining more ground. For businesses, accessibility means a vast market of Python experts. Besides, this language is widespread. Recently it’s been ranked by the Institute of Electronic and Electrical Engineers as the top programming language of 2018.


### 1.2 파이썬의 단점
However, while Python is sometimes referred to as the best programming language for AI, it has its disadvantages.

(1) Bad for large-scale engineering

When it comes to work involving a few hundred programmers, Python clearly losing to Golang scalability. It’s also challenging to use Python if you require a very ordered and disciplined way to do programming. The same is true when you are going to deploy very complex AI systems.

(2) Codebase may be difficult to maintain

Python offers many libraries, supports multiple systems, and third-party integrations. But, such variety often plays against Python.

From many projections, developers state that Python is not easy to maintain. How so? Python lacks several language features like static type system. Also, its syntax is confusing and goes against assumptions that other programming languages make. Plus, libraries related to different versions of Python often conflict with each other. Such conflicts cause problems with configuring specific cluster or even leads to a general stop of working code.

(3) Lack of performance and multicore processing

Another challenge with Python is its performance, specifically CPU and GPU processing. There are ways to get around this challenge, but they are mostly tweaks. What works for specific use cases often just can’t be applied for most common uses.

(4) Too many versions of Python available

Even the most dedicated Python programmers find this point painful. The transition between versions and disconnection between Python 2 and Python 3 are just several issues. Also, simultaneously having several versions can require installing different environments. When you need them ready to work immediately, it can cause a mess and technical problems.

One more challenge that adds developers confusion is packaging systems. Packaging systems in different versions are broken down in different ways which is hard to manage and document. In turn, different packaging systems may require installing multiple environments.

## 2. Golang

### 2.1. Goloang 장점

(1) Libraries written in Go comfortable for Go developers

Golang developers don’t need to call out to libraries written in other languages. Programming a purely Go solution means having fewer pieces from different languages. But the main advantage of having these libraries in Go isn’t deployment, but developer comfort.

(2) Covering vast AI purposes

The number of libraries Golang offers is small (but consistently growing) and addresses a wide range of purposes. Go libraries cover the need for data handling (GoLearn), binary classification problems (Hector), and passing data (Goml). Also, Golang has Theano, a library similar to Python’s TensorFlow. Theano provides Go developers with pieces of algorithms that can be reused.

(3) Good at scale and computations

Unlike Python, Golang scales and performs well within large-scale projects. Another reason to use Golang for AI programming is its speed, especially when it comes to the speed of math computations. To compare, Go copes with complex math problems up to 20-50 times faster than Python.

(4) Minimalism and good code readability

Most of Go’s algorithms stick to a minimalist approach. This allows developers to create very readable code after algorithm implementation. Yet, this minimalist approach can also be a weak point. For instance, when there’s a need for recursive algorithms, which can run slower due to the absence of tail-call optimization.

### 2.2. Golang 단점

(1) Need for deep AI expertise

Some Golang advantages for web development can play against it regarding AI programming. For instance, default multithreading is helpful for Golang web development. However, using multithreading for AI purpose requires seasoned Go developers with deep expertise in data science.

(2) Golang toolkit extension in progress

Of course, Go has its libraries for AI and is capable of covering the most essential purposes, yet the toolkit is not as extensive. Basically, it’s in the process of extension along with Golang community itself. So far, Golang developers have performed about 285k pull requests globally, according to GitHub.

### 3. 결론
Python keeps striking the list of the most demanded languages for AI programming. However, Golang is expanding its territory gradually. So far, Go has served great for web apps. Now it also has good potential for AI programming. Clean codebase, reused algorithms, and good scalability makes Golang a great technology for AI. As Golang company, we truly believe its growing community will contribute much to overall AI programming



# **python for AI**

### 단점
 파이썬에는 개발자를 미치도록 화나게 하는 면이 있지만(공백, 파이썬 2.x와 파이썬 3.x 사이의 극심한 분열, 각기 다른 면에서 부실한 5가지 패키징 시스템 등) AI 관련 작업을 한다면 어느 시점에는 분명 파이썬을 사용하게 된다.

### 장점
 파이썬의 라이브러리는 다른 언어에서 따라올 수 없는 부분이다. 넘파이(NumPy)는 워낙 보편적으로 사용되는 터라 텐서 연산에서 사실상 표준 API 역할을 한다. 판다스(Pandas)는 R의 강력하고 유연한 데이터프레임을 파이썬으로 가져온다. 자연어 처리(NLP)에서는 이름도 유명한 NLTK와 빠른 속도가 장점인 스페이시(SpaCy)가 있다. 머신러닝 쪽에는 역전의 사이킷-런(Scikit-learn)이 있다. 딥 러닝이라면 현재의 모든 라이브러리(텐서플로우(TensorFlow), 파이토치(PyTorch), 체이너(Chainer), 아파치 MXNet(Apache MXNet), 테아노(Theano) 등)가 사실상 파이썬을 가장 우선시하는 프로젝트다.

arXiv에서 첨단 딥 러닝 연구를 살펴보면 십중팔구는 파이썬으로 된 소스 코드를 찾을 수 있다. 파이썬 생태계에는 그 외의 다른 부분도 있다. 아이파이썬(IPython)은 주피터 노트북(Jupyter Notebook)이 되면서 파이썬 중심에서 다소 벗어났지만 주피터 노트북 사용자와 온라인에서 공유되는 노트북의 대부분은 파이썬을 사용한다.

부정할 수 없다. 파이선은 AI 연구의 최전방에 선 언어다. 대부분의 머신러닝과 딥 러닝 프레임워크는 파이썬용으로 만들어지며, AI 분야에서 일하는 거의 모든 사람들이 파이썬을 이야기한다. 하루에 적어도 한 번은 공백 문제 때문에 욕이 나오게 하는 언어임에도 바로 이러한 이유로 AI 프로그래밍 언어 중 1위로 꼽힌다.


원문보기:
http://www.itworld.co.kr/news/109189#csidxfeb44292daafc23b98b6f2ed89b1171 
