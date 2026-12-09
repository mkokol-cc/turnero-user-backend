# TECHNICAL PROFILE — turnero-user-backend

## 1. Identificación del proyecto
- **Nombre:** turnero-user-backend
- **URL:** https://github.com/mkokol-cc/turnero-user-backend
- **Visibilidad:** PUBLIC
- **Tipo:** backend
- **Estado (evaluado):** legacy/inactivo
- **Es demo:** No determinable / No evidente
- **Fecha de creación:** 2023-06-27
- **Última actualización (repo):** 2023-06-27
- **Último push:** 2023-06-27
- **Rama por defecto:** main
- **Cantidad de ramas (observadas por API):** 1
- **Commits (muestra):** 1 commits recientes recuperados (límite API); total histórico no determinable sin paginación completa.
- **Último commit (mensaje):** first commit
- **Lenguaje principal:** Java
- **Lenguajes (bytes):** Java (55976 bytes)
- **Tamaño repo:** 186 KB (metadato GitHub)
- **Completitud de inspección:** alta (cobertura amplia de archivos clave)

## 2. Resumen ejecutivo técnico
turnero-user-backend es un proyecto clasificado como backend en el dominio turnero/reservas/citas, con estado legacy/inactivo según última actividad (2023-06-27). La evidencia inspeccionada muestra un stack centrado en Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, QA Automation (básico), con potencial de portfolio 8/10 y complejidad técnica estimada 8/10 (confianza 8/10).

## 3. Objetivo y problema que resuelve
- **Descripción declarada:** Sin descripción declarada en GitHub.
- **Objetivo técnico inferido:** Proyecto de tipo backend en dominio turnero/reservas/citas (objetivo inferido de estructura/código; requiere confirmación de negocio).
- **Problema de negocio/dominio:** turnero/reservas/citas (inferido a partir de nombre, estructura y código; no hay evidencia de requerimientos formales en el repo).
- **Evidencia:** `bin/pom.xml, pom.xml, src/main/java/com/sistema/examenes/controladores/AuthenticationController.java`.

## 4. Descripción funcional
- **Tipo de aplicación:** backend.
- **Dominio:** turnero/reservas/citas.
- **Usuarios previstos (inferidos):** 
- Clientes/usuarios finales que reservan turnos
- Administradores/operadores del negocio
- **Módulos/áreas funcionales detectadas:** 
- Backend - controladores: `AuthenticationController.java`, `UsuarioController.java`, `MPWebController.java`, `MercadoPagoSandboxRestController.java`
- Servicios/lógica: `PreferenceService.java`, `UsuarioService.java`
- Persistencia/repositorios: `LicenciaRepository.java`, `PagoRepository.java`, `UsuarioRepository.java`
- Modelo de datos: `Usuario`, `Licencia`, `Pago`

## 5. Funcionalidades principales
### Implementadas / verificables en código
- Exposición de endpoints REST (evidencia: 13 mapeos detectados)
- Capa de controladores backend (4 archivos)
- Capa/servicios de lógica de negocio (2 archivos detectados)
- Acceso a datos con repositorios Spring Data (3 archivos)
- Modelado de entidades persistentes (3 entidades detectadas)
- Mecanismos de autenticación/autorización (indicios en código/config)
- Integración con MercadoPago (indicios en código/dependencias)
- Presencia de pruebas automatizadas (1 archivos de test/spec)
- Manejo de archivos/uploads (indicio)

### Parcialmente implementadas / con evidencia incompleta
- Pipeline CI/CD no evidenciado.
- Documentación formal de API (OpenAPI/Swagger) no evidenciada.

### Planificadas / no implementadas / no determinables
- No determinado / no evidenciado en la inspección.

## 6. Arquitectura del software
- **Estilo observado:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security, Modelo de entidades JPA.
- **Patrones/capas detectadas:** Capa de controladores (Spring MVC/REST), Capa de repositorios (Spring Data), Capa de servicios, Configuración de seguridad Spring Security, Modelo de entidades JPA.
- **Separación de responsabilidades:** Presente (capas controller/service/repository/component detectadas).
- **Estructura de directorios (muestra):** `.gitignore, .mvn/wrapper/maven-wrapper.jar, .mvn/wrapper/maven-wrapper.properties, bin/.gitignore, bin/.mvn/wrapper/maven-wrapper.jar, bin/.mvn/wrapper/maven-wrapper.properties, bin/mvnw, bin/mvnw.cmd, bin/pom.xml, bin/src/main/java/com/sistema/examenes/SistemaExamenesBackendApplication.class, bin/src/main/java/com/sistema/examenes/configuraciones/JwtAuthenticationEntryPoint.class, bin/src/main/java/com/sistema/examenes/configuraciones/JwtAuthenticationFilter.class...`
- **Indicadores de componentes principales:** controladores=4, servicios=2, repositorios=3, entidades=3, componentes Angular=0.

## 7. Stack tecnológico
- **Lenguajes:** Java (55976 bytes)
- **Frameworks:** Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web
- **Librerías:** JJWT, Lombok, Spring Mail
- **Bases de datos:** MySQL, PostgreSQL
- **Infraestructura:** No evidenciada
- **Testing:** Pruebas Java (src/test)
- **Integraciones:** MercadoPago

## 8. Implementación del backend
- **Presencia:** Sí
- **Controladores:** 4 (`AuthenticationController.java, UsuarioController.java, MPWebController.java, MercadoPagoSandboxRestController.java`)
- **Servicios:** 2 Java / 0 TS
- **Repositorios:** 3
- **Endpoints detectados (muestra):**
| Método | Ruta | Handler | Archivo |
|---|---|---|---|
| GET | `/actual-usuario` | `obtenerUsuarioActual` | `src/main/java/com/sistema/examenes/controladores/AuthenticationController.java` |
| GET | `/usuarios/{username}` | `obtenerUsuario` | `src/main/java/com/sistema/examenes/controladores/UsuarioController.java` |
| POST | `/usuarios/` | `guardarUsuario` | `src/main/java/com/sistema/examenes/controladores/UsuarioController.java` |
| POST | `/usuarios/editar` | `editarUsuario` | `src/main/java/com/sistema/examenes/controladores/UsuarioController.java` |
| DELETE | `/usuarios/{usuarioId}` | `eliminarUsuario` | `src/main/java/com/sistema/examenes/controladores/UsuarioController.java` |
| GET | `/mp/generic` | `success` | `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MPWebController.java` |
| GET | `/mp/createAndRedirect/{id}` | `createAndRedirect` | `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java` |
| GET | `/mp/success` | `success` | `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java` |
| GET | `/mp/failure` | `failure` | `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java` |
| POST | `/mp/create` | `createPreference` | `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java` |
| POST | `/mp/refresh-payment-state/{idPago}` | `actualizarEstadoPago` | `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java` |
| POST | `/email/bienvenida/{email}` | `mailBienvenida` | `src/main/java/com/sistema/examenes/email/EmailSender.java` |
| POST | `/email/wpp` | `sendWpp` | `src/main/java/com/sistema/examenes/email/EmailSender.java` |
- **Validaciones / manejo de errores:** No evidenciado claramente en inspección estática.
- **Observación:** Lógica de negocio concentrada en capa service (patrón habitual Spring) — verificar por evidencia de archivos.

## 9. Implementación del frontend
- **Presencia:** No evidenciada / no aplica
- **Componentes Angular:** 0
- **Rutas detectadas (muestra):** 
- No determinado / no evidenciado en la inspección.
- **Servicios frontend:** 0
- **Gestión de estado:** No aplica / no evidenciado
- **Formularios/validaciones:** No evidenciado.
- **Comunicación con API:** HttpClient/servicios HTTP detectados.

## 10. Diseño y persistencia de datos
- Entidades JPA detectadas: 3 (ver sección de modelo).
- Repositorios Spring Data detectados: 3.
- Motores/tecnologías declaradas: MySQL, PostgreSQL.
- Configuración de datasource en properties/yml (indicio).
- Relaciones JPA declaradas (@OneToMany/@ManyToOne/etc.).
- **Entidades (muestra):**
- - `Usuario` (`src/main/java/com/sistema/examenes/modelo/usuario/Usuario.java`)
- - `Licencia` (`src/main/java/com/sistema/examenes/modelo/usuario/pagos/Licencia.java`)
- - `Pago` (`src/main/java/com/sistema/examenes/modelo/usuario/pagos/Pago.java`)

## 11. APIs e integraciones
- **APIs expuestas:** Sí, REST (según endpoints detectados)
- **Integraciones externas:** MercadoPago
- **Comunicación interna:** Frontend Angular consume backend vía HTTP (indicio)

## 12. Seguridad
- Configuración Spring Security detectada.
- Manejo de JWT/filtro de autenticación detectado en código.
- Uso de PasswordEncoder/BCrypt para hash de contraseñas (indicio).
- Reglas de autorización por roles/authorities (indicio).

## 13. Infraestructura y DevOps
- No se detectaron artefactos DevOps/CI-CD en el árbol inspeccionado.
- **Variables de entorno / configuración:** application.properties/yml o .env.example detectados (indicio)

## 14. Testing y calidad
- Archivos de prueba detectados: 1.
- Herramienta/indicio: Pruebas Java (src/test).
- **Lint/format (observable):** No evidenciado.
- **Calidad estructural:** separación por capas/componentes observable.

## 15. Competencias técnicas demostradas
| Competencia | Evidencia de implementación | Tecnologías | Evidencia (archivos) | Profundidad |
|---|---|---|---|---|
| Diseño/implementación de API backend | Controladores/handlers REST detectados (4 controladores, 13 mapeos). | Spring Web/REST, Java | `src/main/java/com/sistema/examenes/controladores/AuthenticationController.java; src/main/java/com/sistema/examenes/controladores/UsuarioController.java; src/main/java/com/sistema/examenes/modelo/usuario/pagos/MPWebController.java` | Intermedia |
| Encapsulación de lógica de negocio | Capa de servicios separada (2 servicios). | Spring Service / servicios TS | `src/main/java/com/sistema/examenes/modelo/usuario/pagos/PreferenceService.java; src/main/java/com/sistema/examenes/servicios/UsuarioService.java` | Básica |
| Persistencia y modelado de datos | Entidades JPA: 3; repositorios: 3. | Spring Data JPA, Java | `src/main/java/com/sistema/examenes/modelo/usuario/Usuario.java; src/main/java/com/sistema/examenes/modelo/usuario/pagos/Licencia.java; src/main/java/com/sistema/examenes/repositorios/LicenciaRepository.java; src/main/java/com/sistema/examenes/repositorios/PagoRepository.java` | Intermedia |
| Seguridad y control de acceso | Indicios de JWT/guards/interceptores/config de seguridad en código. | Spring Security/JWT/Angular guards | `bin/pom.xml; bin/pom.xml; bin/pom.xml` | Intermedia |
| Testing automatizado (evidencia parcial) | 1 archivos de prueba/spec detectados. | Pruebas Java (src/test) | `src/test/java/com/sistema/examenes/SistemaExamenesBackendApplicationTests.java` | Básica |
| Integración con servicios externos | Integraciones detectadas: MercadoPago. | MercadoPago | `pom.xml; src/main/java/com/sistema/examenes/modelo/usuario/pagos/MPWebController.java; src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java` | Intermedia |


## 16. Estado actual del proyecto
- **Estado:** legacy/inactivo
- **Última actividad:** 2023-06-27
- **Mantenibilidad (observada):** media
- **Documentación existente:** README mínimo/ausente
- **Facilidad de instalación (estimada):** media si hay manifests (pom/package/docker) (no ejecutado).

## 17. Limitaciones y deuda técnica
- README ausente o mínimo: reduce contexto funcional declarativo.
- No se observó configuración de CI/CD en los archivos inspeccionados.
- Deuda técnica adicional: Sin CI/CD observable; reproducibilidad de despliegue depende de configuración manual.
- Deuda técnica adicional: Dependencias SNAPSHOT o configuración inestable (indicio en pom.xml).

## 18. Evaluación de valor profesional
- Complejidad técnica: **8/10** — basada en cantidad de módulos, stack, endpoints/entidades/componentes e integraciones detectadas.
- Profundidad de implementación: **7/10** — basada en capas presentes, volumen de artefactos y señales de seguridad/testing.
- Calidad técnica observable: **6/10** — basada en estructura, configuración, tests/CI y validaciones visibles (inspección estática).
- Relevancia profesional: **8/10** — alineación con prácticas demandadas (APIs, SPA, persistencia, integraciones).
- Potencial de portfolio: **8/10** — valor demostrativo para procesos de selección.
- Calidad documental observable: **4/10** — README/manifests/docs detectados (no incluye este informe generado).
- **Justificación global:** Evaluación conservadora basada en evidencia estática inspeccionada remotamente; no se ejecutó build ni tests.

## 19. Perfiles laborales relacionados
- Backend Developer
- Java Developer
- QA Automation (básico)

## 20. Conclusiones técnicas
turnero-user-backend es un proyecto clasificado como backend en el dominio turnero/reservas/citas, con estado legacy/inactivo según última actividad (2023-06-27). La evidencia inspeccionada muestra un stack centrado en Spring Boot (Maven), Spring Data JPA, Spring Security, Spring Web y una orientación técnica backend orientada a servicios. El valor profesional principal está en Backend Developer, Java Developer, QA Automation (básico), con potencial de portfolio 8/10 y complejidad técnica estimada 8/10 (confianza 8/10).
- **Recomendación para portfolio:** Priorizar en portfolio técnico por evidencia de implementación completa relativa.
