# Création du projet backend

Nous utilisons ici IntellIJ et spring initalizr. (Si vous n'avez pas la version ultimate, vous pouvez utilisez le site https://start.spring.io/)

![image](https://github.com/user-attachments/assets/62b3fa6c-1b70-4385-8383-bb3c46955806)

Ensuite nous choisissons les dépendances nécessaires 

![image](https://github.com/user-attachments/assets/b305667d-f3e9-4ae7-b21b-02fe8ceb58d0)

Puis nous lançons la création du projet.

On se retrouve avec la structure suivante 

![image](https://github.com/user-attachments/assets/49aa9f6a-9a38-41ea-a704-d25e3d79b6be)

Vous pouvez importer le projet comme un projet maven

![image](https://github.com/user-attachments/assets/3b05c0b7-f692-4f33-9832-f9d6d55d6fba)


La première étape est de lancer le tests d'intégration présent pour s'assurer que tout va bien ou de lancer l'application spring boot

![image](https://github.com/user-attachments/assets/ab98b888-8320-4639-b7de-0ca9138496ba)

ou le lancement de l'application 
![image](https://github.com/user-attachments/assets/29910b2b-6595-49df-a643-b692e928d8ed)

Ensuite, nous souhaitons exposer une première api qui permet de lister l'ensemble des fruits. 
Pour commencer, un fruit est décris par son identifiant, son nom.

La première étape serait d'écrire un test d'intégration décrivant notre intention. Ici nous choisissons le suffixe IT pour indiquer qu'on écrit un test d'intégration.

![image](https://github.com/user-attachments/assets/fa6f8f0f-11e0-40c3-9ce3-bc0243e21b91)

Ici on souhaite utiliser AssertJ comme librairie d'assertions à la place de celle fourni par défaut par Junit5. 
Ajoutons cette dépendance dans le pom décrivant les dépendances de notre application.

![image](https://github.com/user-attachments/assets/c1071616-3ffe-48a4-a1ce-bc8dc1f2c976)

On décrit notre intention de récupérer une liste de fruits quand la route /fruits est sollicité via notre test d'intégration
```java

package bj.fruitsetlegumes.api;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@SpringBootTest
@AutoConfigureMockMvc
public class FruitsRessourcesIT {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void shouldReturnAllFruits() throws Exception {
        String expectedFruitsJson = """
                [
                    {"id": 1, "name": "Mangue"},
                    {"id": 2, "name": "Ananas"},
                    {"id": 3, "name": "Coco"}
                ]
                """;

        this.mockMvc.perform(get("/fruits"))
            .andExpect(status().isOk())
            .andExpect(content().json(expectedFruitsJson));
    }
}

```
on lance ce test et sans surprise ce dernier échoue car nous n'avons pas encore implémenter la route /fruits. Ici nous faisons le choix de ne pas lancer le serveur web avec l'utilisation de MockMvc. Si vous voulez lancer un serveur web ,passer par TestRestTemplate.

```java
......

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.3.5)

2024-10-27T12:18:37.195+01:00  INFO 1142386 --- [api] [           main] b.f.api.FruitsRessourcesIT               : Starting FruitsRessourcesIT using Java 21.0.1 with PID 1142386 (started by sare in /home/sare/workspaces/api)
2024-10-27T12:18:37.197+01:00  INFO 1142386 --- [api] [           main] b.f.api.FruitsRessourcesIT               : No active profile set, falling back to 1 default profile: "default"
2024-10-27T12:18:38.089+01:00  INFO 1142386 --- [api] [           main] o.s.b.t.m.w.SpringBootMockServletContext : Initializing Spring TestDispatcherServlet ''
2024-10-27T12:18:38.089+01:00  INFO 1142386 --- [api] [           main] o.s.t.web.servlet.TestDispatcherServlet  : Initializing Servlet ''
2024-10-27T12:18:38.091+01:00  INFO 1142386 --- [api] [           main] o.s.t.web.servlet.TestDispatcherServlet  : Completed initialization in 1 ms
2024-10-27T12:18:38.113+01:00  INFO 1142386 --- [api] [           main] b.f.api.FruitsRessourcesIT               : Started FruitsRessourcesIT in 1.091 seconds (process running for 1.696)
WARNING: A Java agent has been loaded dynamically (/home/sare/.m2/repository/net/bytebuddy/byte-buddy-agent/1.14.19/byte-buddy-agent-1.14.19.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

MockHttpServletRequest:
      HTTP Method = GET
      Request URI = /fruits
       Parameters = {}
          Headers = []
             Body = null
    Session Attrs = {}

Handler:
             Type = org.springframework.web.servlet.resource.ResourceHttpRequestHandler

Async:
    Async started = false
     Async result = null

Resolved Exception:
             Type = org.springframework.web.servlet.resource.NoResourceFoundException

ModelAndView:
        View name = null
             View = null
            Model = null

FlashMap:
       Attributes = null

MockHttpServletResponse:
           Status = 404
    Error message = No static resource fruits.
          Headers = [Vary:"Origin", "Access-Control-Request-Method", "Access-Control-Request-Headers"]
     Content type = null
             Body = 
    Forwarded URL = null
   Redirected URL = null
          Cookies = []

java.lang.AssertionError: Status expected:<200> but was:<404>
Expected :200
Actual   :404
<Click to see difference>


	at org.springframework.test.util.AssertionErrors.fail(AssertionErrors.java:59)
	at org.springframework.test.util.AssertionErrors.assertEquals(AssertionErrors.java:122)
	at org.springframework.test.web.servlet.result.StatusResultMatchers.lambda$matcher$9(StatusResultMatchers.java:637)
	at org.springframework.test.web.servlet.MockMvc$1.andExpect(MockMvc.java:214)
	at bj.fruitsetlegumes.api.FruitsRessourcesIT.shouldReturnAllFruits(FruitsRessourcesIT.java:30)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)


Process finished with exit code 255

```
On a une erreur 404 car la route n'existe pas encore.

Créons ensuite une classe de ressource REST qu'on met dans le package rest

```java

package bj.fruitsetlegumes.api.rest;

import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class FruitsRessource {
    
    public @ResponseBody List<Fruit> getFruits() {
        return List.of();
    }
}


````
 
On voit que la classe Fruit n'existe pas encore. Créons un record Fruit dans le package domain.entities et importons là dans notre controller FruitsRessource

```java
package bj.fruitsetlegumes.api.domain.entities;

public record Fruit(Integer id, String name) {
}

// FruitsRessource
package bj.fruitsetlegumes.api.rest;

import bj.fruitsetlegumes.api.domain.entities.Fruit;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class FruitsRessource {

    public @ResponseBody List<Fruit> getFruits() {
        return List.of();
    }
}


```
Pour faire passer notre test au vert nous pouvons donc renvoyer rapidement depuis le controller, les mêmes information que dans notre test.

```java

package bj.fruitsetlegumes.api.rest;

import bj.fruitsetlegumes.api.domain.entities.Fruit;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class FruitsRessource {

    @RequestMapping("/fruits")
    public @ResponseBody List<Fruit> getFruits() {
        return List.of(new Fruit(1, "Mangue"), new Fruit(2, "Ananas"), new Fruit(3, "Coco"));
    }
}


```

En relançant les tests, il devrait passer au vert \o/.

Ce n'est pas fini, on ne va pas renvoyer une tel réponse à nos consommateurs d'api. Nous avons besoin que la réponse change. Pour cela nous avons besoin de la notion de usecase de récupération des fruits.(Ceci est notre étape de refacto)

```java

package bj.fruitsetlegumes.api.domain.usecases;

import bj.fruitsetlegumes.api.domain.entities.Fruit;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class GetAllFruitsUsecase {

    public List<Fruit> getFruitList() {
        return List.of(new Fruit(1, "Mangue"), new Fruit(2, "Ananas"), new Fruit(3, "Coco"));
    }
}

//FruitsRessource

package bj.fruitsetlegumes.api.rest;

import bj.fruitsetlegumes.api.domain.entities.Fruit;
import bj.fruitsetlegumes.api.domain.usecases.GetAllFruitsUsecase;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class FruitsRessource {

    private GetAllFruitsUsecase getAllFruitsUsecase;

    public FruitsRessource(GetAllFruitsUsecase getAllFruitsUsecase) {
        this.getAllFruitsUsecase = getAllFruitsUsecase;
    }

    @RequestMapping("/fruits")
    public @ResponseBody List<Fruit> getFruits() {
        return getAllFruitsUsecase.getFruitList();
    }

}

```

Maintenant nous allons introduire la notion de repository pour exprimer cette notion de récupération des fruits depuis un système extérieur, permettant de sauvegarder.





