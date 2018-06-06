# Trabalho Engenharia de Software II
Este projeto tem por finalidade estudar, princípios básicos do framework JavaFX.

### **Objetivo:**

O JavaFX é uma plataforma adicional de software que expande o poder do Java, permitindo que os desenvolvedores usem qualquer biblioteca Java em aplicações JavaFX. Dessa forma, os desenvolvedores podem expandir seus recursos no Java e aproveitar a tecnologia de apresentação que o JavaFX fornece para criar experiências visuais envolventes. Como usuário, você será capaz de executar as aplicações JavaFX em um browser ou arrastá-las e soltá-las na área de trabalho.

### **Vantagens do JavaFX:**
* Permite que os desenvolvedores integrem gráficos de vetor, recursos Web de animação, áudio e vídeo em uma aplicação rica, interativa e imersiva.

* Estende a tecnologia Java permitindo o uso de qualquer biblioteca Java em uma aplicação JavaFX.

* Permite um fluxo de trabalho eficiente de designer para desenvolvedor, no qual os designers podem trabalhar com suas ferramentas preferidas, em colaboração com desenvolvedores.

### **Desvantagens do JavaFX:**
* Runtime maior.

* Maturidade e penetração de mercado.

### **Pré-Requisitos:**
* Ultima versão Java JDK 8 (Que inclua o JavaFX 8).
* Scene Builder 2.0 ou posterior.

### **Vídeo Tutorial de instalação, configuração(Netbeans) e apresentação do projeto:**

[Instalação e configuração](https://www.youtube.com/watch?v=z3dkbpDDTM0&feature=youtu.be)

[Apresentação do Projeto](https://www.youtube.com/watch?v=h9IGP1kH4eU&feature=youtu.be)

### **Rodando o Projeto:**

	Baixe e Instale a IDE NetBeans pegue a versão TODO 221 MB livre(s)
	https://netbeans.org/downloads/

	Baixe e instale o JavaFX Scene Builder 2.0 Related Downloads para NetBeans
	http://www.oracle.com/technetwork/java/javafxscenebuilder-1x-archive-2199384.html
	
	Clone o projeto Calculadora.
	
	Abra o NetBeans -> Arquivo -> Abrir Projeto...
	
	Execute o Projeto.

Obs: sempre que você abre o FXMLDocument.fxml dentro do NetBeans ele abre no JavaFX Scene Builder.

### **Documentação**

[Português](http://www.oracle.com/technetwork/pt/java/javafx/documentation/index.html)

[Inglês](https://docs.oracle.com/javase/8/javafx/api/toc.htm)

### **Comparação sobre a evolução do Java AWT até o JavaFX:**

**Conclusão:**
Primeiramente tivemos o AWT no qual deixava que o próprio sistema operacional mostrasse os componente, por exemplo, um botão era diferente do windows para o linux. Em seguida o Swing (que ainda usava algumas coisas do AWT, porém não deixava mais o sistema operacional mostrar os componentes), Agora temos o JavaFX que não usa mais nada do Swing ou AWT e roda em cima do Prisma(engine gráfica), não em cima do Java2d como os anteriores fazem ficando completamente independente das APIs gráficas existentes do Java (Java2d, Swing e AWT) e para facilitar a criação e customização de interfaces, os desenvolvedores contam com o FXML, uma linguagem baseada em XML capaz de manipular componentes usando HTML e CSS.