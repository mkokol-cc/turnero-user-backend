# EVIDENCE — turnero-user-backend

Evidencia técnica extraída por inspección remota (GitHub API) sin clonado local del repositorio.

## Archivos y artefactos clave
- `bin/pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `pom.xml` — Manifiesto Maven: dependencias y stack backend.
- `src/main/java/com/sistema/examenes/controladores/AuthenticationController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/controladores/UsuarioController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/repositorios/LicenciaRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/PagoRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/repositorios/UsuarioRepository.java` — Repositorio: acceso a datos.
- `src/main/java/com/sistema/examenes/servicios/UsuarioService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MPWebController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java` — Controlador: endpoints/capa de entrada.
- `src/main/java/com/sistema/examenes/modelo/usuario/pagos/PreferenceService.java` — Servicio: lógica de negocio.
- `src/main/java/com/sistema/examenes/modelo/usuario/Authority.java` — Archivo relevante de implementación/configuración.
- `src/main/java/com/sistema/examenes/modelo/usuario/JwtRequest.java` — Seguridad/autenticación.
- `src/main/java/com/sistema/examenes/modelo/usuario/JwtResponse.java` — Seguridad/autenticación.
- `src/main/java/com/sistema/examenes/configuraciones/JwtAuthenticationEntryPoint.java` — Seguridad/autenticación.
- `src/main/java/com/sistema/examenes/configuraciones/JwtAuthenticationFilter.java` — Seguridad/autenticación.
- `src/main/java/com/sistema/examenes/configuraciones/JwtUtils.java` — Seguridad/autenticación.
- `src/main/java/com/sistema/examenes/configuraciones/MySecurityConfig.java` — Seguridad/autenticación.
- `bin/src/main/java/com/sistema/examenes/controladores/AuthenticationController.class` — Archivo relevante de implementación/configuración.
- `bin/src/main/java/com/sistema/examenes/modelo/Authority.class` — Archivo relevante de implementación/configuración.
- `bin/src/main/java/com/sistema/examenes/modelo/JwtRequest.class` — Seguridad/autenticación.
- `bin/src/main/java/com/sistema/examenes/modelo/JwtResponse.class` — Seguridad/autenticación.
- `bin/src/main/java/com/sistema/examenes/configuraciones/JwtAuthenticationEntryPoint.class` — Seguridad/autenticación.
- `bin/src/main/java/com/sistema/examenes/configuraciones/JwtAuthenticationFilter.class` — Seguridad/autenticación.
- `bin/src/main/java/com/sistema/examenes/configuraciones/JwtUtils.class` — Seguridad/autenticación.

## Endpoints REST detectados (muestra)
- `GET /actual-usuario` -> `obtenerUsuarioActual` (src/main/java/com/sistema/examenes/controladores/AuthenticationController.java)
- `GET /usuarios/{username}` -> `obtenerUsuario` (src/main/java/com/sistema/examenes/controladores/UsuarioController.java)
- `POST /usuarios/` -> `guardarUsuario` (src/main/java/com/sistema/examenes/controladores/UsuarioController.java)
- `POST /usuarios/editar` -> `editarUsuario` (src/main/java/com/sistema/examenes/controladores/UsuarioController.java)
- `DELETE /usuarios/{usuarioId}` -> `eliminarUsuario` (src/main/java/com/sistema/examenes/controladores/UsuarioController.java)
- `GET /mp/generic` -> `success` (src/main/java/com/sistema/examenes/modelo/usuario/pagos/MPWebController.java)
- `GET /mp/createAndRedirect/{id}` -> `createAndRedirect` (src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java)
- `GET /mp/success` -> `success` (src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java)
- `GET /mp/failure` -> `failure` (src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java)
- `POST /mp/create` -> `createPreference` (src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java)
- `POST /mp/refresh-payment-state/{idPago}` -> `actualizarEstadoPago` (src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java)
- `POST /email/bienvenida/{email}` -> `mailBienvenida` (src/main/java/com/sistema/examenes/email/EmailSender.java)
- `POST /email/wpp` -> `sendWpp` (src/main/java/com/sistema/examenes/email/EmailSender.java)

## Entidades JPA detectadas
- `Usuario` (src/main/java/com/sistema/examenes/modelo/usuario/Usuario.java)
- `Licencia` (src/main/java/com/sistema/examenes/modelo/usuario/pagos/Licencia.java)
- `Pago` (src/main/java/com/sistema/examenes/modelo/usuario/pagos/Pago.java)

## Señales técnicas (búsqueda en código)
- **Seguridad/JWT:**
  - `bin/pom.xml:51` — `<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->`
  - `bin/pom.xml:54` — `<artifactId>jjwt</artifactId>`
  - `pom.xml:59` — `<!-- https://mvnrepository.com/artifact/io.jsonwebtoken/jjwt -->`
  - `pom.xml:62` — `<artifactId>jjwt</artifactId>`
  - `src/main/java/com/sistema/examenes/controladores/AuthenticationController.java:22` — `import com.sistema.examenes.configuraciones.JwtUtils;`
- **Persistencia/DB:**
  - `src/main/java/com/sistema/examenes/repositorios/LicenciaRepository.java:3` — `import org.springframework.data.jpa.repository.JpaRepository;`
  - `src/main/java/com/sistema/examenes/repositorios/LicenciaRepository.java:9` — `public interface LicenciaRepository extends JpaRepository<Licencia, Long>{`
  - `src/main/java/com/sistema/examenes/repositorios/PagoRepository.java:3` — `import org.springframework.data.jpa.repository.JpaRepository;`
  - `src/main/java/com/sistema/examenes/repositorios/PagoRepository.java:9` — `public interface PagoRepository extends JpaRepository<Pago, Long>{`
  - `src/main/java/com/sistema/examenes/repositorios/UsuarioRepository.java:3` — `import org.springframework.data.jpa.repository.JpaRepository;`
- **Integraciones:**
  - `pom.xml:82` — `<groupId>com.mercadopago</groupId>`
  - `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MPWebController.java:3` — `import com.mercadopago.exceptions.MPException;`
  - `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java:32` — `import com.mercadopago.MercadoPago;`
  - `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java:33` — `import com.mercadopago.exceptions.MPException;`
  - `src/main/java/com/sistema/examenes/modelo/usuario/pagos/MercadoPagoSandboxRestController.java:34` — `import com.mercadopago.resources.Payment;`
- **Testing:**
  - `src/test/java/com/sistema/examenes/SistemaExamenesBackendApplicationTests.java:20` — `@Test`
  - `hs_err_pid3192.log:474` — `Event: 29.369 Thread 0x000000004f488cf0 Exception <a 'java/lang/NoSuchMethodError'{0x00000000e2a4e628}: 'java.lang.Object java.lang.invoke.DirectMethodHandle$Ho`
  - `hs_err_pid3192.log:482` — `Event: 39.046 Thread 0x000000004f488cf0 Exception <a 'java/lang/NoSuchMethodError'{0x00000000e2a27340}: 'java.lang.Object java.lang.invoke.DirectMethodHandle$Ho`
  - `hs_err_pid3192.log:484` — `Event: 39.381 Thread 0x000000004f488cf0 Exception <a 'java/lang/NoSuchMethodError'{0x00000000e2ad3ba8}: 'void java.lang.invoke.DirectMethodHandle$Holder.invokeS`
  - `hs_err_pid3484.log:163` — `j  java.util.concurrent.AbstractExecutorService.submit(Ljava/util/concurrent/Callable;)Ljava/util/concurrent/Future;+20 java.base@17.0.5`
- **CI/CD:**
  - `bin/mvnw:251` — `curl --user $MVNW_USERNAME:$MVNW_PASSWORD -o "$wrapperJarPath" "$jarUrl" -f`
  - `hs_err_pid6356.log:262` — `Event: 1.137 Thread 0x000000004ccfe820  640       1       java.lang.invoke.MemberName::getType (19 bytes)`

## Nota de trazabilidad
Las conclusiones del TECHNICAL_PROFILE se basan en los archivos listados arriba y en la metadata de GitHub (commits, lenguajes, árbol). No se ejecutó el proyecto ni se realizaron pruebas en runtime.
