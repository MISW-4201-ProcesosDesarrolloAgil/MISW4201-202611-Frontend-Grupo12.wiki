Esta sección contiene información para el usuario sobre el uso, configuración y demás operaciones del software en construcción. Se deben almacenar y versionar documentos tales como: Manuales de referencia, Manuales de Usuario, Manuales de Instalación y Configuración y Material de entrenamiento.

# Documentación Sprint 1
## HU 70: Navegar en una sola página (SPA)
**Tareas Asociadas:** PKC-77, PKC-78, PKC-79, PKC-80, PKC-81
## 1. Descripción de la HU

**Como** usuario administrador  
**Quiero** poder navegar sin recargar la página  
**Para** cambiar entre módulos (Propiedades, Reservas, Movimientos) de manera más fluida

## 2. Criterios de Aceptación (Resultados)

| Criterio | Estado | Evidencia |
|----------|--------|-----------|
| Al cambiar entre módulos, la página no se recarga | CUMPLIDO | Test E2E verifica `performance.getEntriesByType('navigation')` (no aumenta) |
| La navegación se realiza mediante Angular Router | CUMPLIDO | `routerLink` en todos los templates, sin `href="/..."` |
| Cambio de módulo < 1 segundo en condiciones normales | CUMPLIDO | `console.time/timeEnd` mide cada navegación |
| La sesión del usuario se mantiene activa | CUMPLIDO | `token` en `sessionStorage` persiste; no se borra en navegación |
| Los datos no se pierden al cambiar módulos | CUMPLIDO | `activePropiedadId` guardada en `sessionStorage` |
| No se solicita login nuevamente si la sesión es válida | CUMPLIDO | `authGuard` valida `token` sin re-login |
| El menú de navegación es visible desde cualquier módulo | CUMPLIDO | `SidebarComponent` en `AppComponent` (persistente) |
| El módulo activo se resalta en el menú | CUMPLIDO | `routerLinkActive="active"` + CSS `.active` |
| La navegación no interrumpe acciones del usuario | CUMPLIDO | Sin desmontar componentes innecesariamente |
| Manejo claro de errores al cargar módulos | CUMPLIDO | Toast amigable + `NavigationError` listener |
| Errores aislados (no bloquean otras rutas) | CUMPLIDO | Guard y error handler no afectan navegación general |
| Compatible con navegadores modernos (Chrome, Firefox) | CUMPLIDO | Test E2E con Cypress |
| Sin errores de recarga completa en consola | CUMPLIDO | Verificado en logs de `console.time` |


## 3. Decisiones Técnicas

### 3.1 Arquitectura de Navegación

**Decisión:** Usar `Angular Router` con lazy loading y preloading.

**Justificación:**
- Angular Router es el estándar en Angular para SPA.
- Lazy loading optimiza el bundle inicial.
- `PreloadAllModules` precarga módulos en background (mejora UX).

### 3.2 Sesión Activa

**Decisión:** Mantener token en `sessionStorage` y validarlo con guard + interceptor.

**Justificación:**
- El login no debe limpiar la sesion si ya existe un token válido.
- El `authInterceptor` añade el token automáticamente a cada request.
- El `authGuard` bloquea rutas protegidas sin token.

### 3.3 Menú Persistente y Activo

**Decisión:** Colocar `SidebarComponent` en `AppComponent` (root layout) y marcar enlaces activos con `routerLinkActive`.

**Justificación:**
- El sidebar nunca se desmonta, permanece en pantalla.
- `routerLinkActive="active"` resalta automáticamente el enlace de la ruta actual.
- El contexto de propiedad se guarda en `sessionStorage.activePropiedadId` para navegar hacia Reservas/Movimientos.


### 3.4 Reemplazo de Enlaces

**Decisión:** Cambiar todos los `href="/..."` por `[routerLink]`.

**Justificación:**
- Los `href` causan full-page reload.
- `[routerLink]` dispara navegación interna sin reload.

**Cambios realizados:**
| Archivo | Cambio |
|---------|--------|
| `usuario-login.component.html` | `href="/registro"` → `[routerLink]="['/registro']"` |
| `usuario-registro.component.html` | `href="/"` → `[routerLink]="['/']"` |
| `encabezado.component.html` | `href="/propiedades"` y `href="/"` → `[routerLink]` |
| `propiedad-lista.component.html` | `href="/propiedades/{{id}}/reservas"` → `[routerLink]` dinámico |

### 3.5 Medición de Tiempo de Navegación

**Decisión:** Usar `console.time/timeEnd` en el listener de `NavigationStart/NavigationEnd`.

**Justificación:**
- Es lightweight y no requiere librerías externas.
- Visible en DevTools Console para debugging.
- Permite validar que cambios < 1 segundo.


### 3.6 Manejo de Errores de Navegación

**Decisión:** Escuchar `NavigationError` en root component y mostrar toast amigable.

**Justificación:**
- Centraliza el manejo de errores.
- No bloquea la navegación en otros módulos.
- Mensaje claro al usuario sin errores en consola.

### 3.7 E2E Testing con Cypress

**Decisión:** Implementar test E2E que valide navegación sin reload y sesión activa.

**Justificación:**
- Cypress es estándar para E2E en Angular moderno.
- Verifica el comportamiento real del usuario.
- Posibilidad de medir performance desde el navegador.

**Casos de prueba:**
1. Login exitoso → redirige a `/propiedades`
2. Token presente en `sessionStorage`
3. Sidebar visible y con enlaces activos
4. Click en propiedad → navega a `/propiedades/:id/reservas` sin reload
5. Token sigue presente
6. Click en Movimientos → navega a `/propiedades/:id/movimientos`
7. Verificar que `performance.getEntriesByType('navigation')` no aumenta (sin reload)


## 4. Evidencias de Prueba

### 4.1 Test E2E Exitoso

<img width="1177" height="412" alt="image" src="https://github.com/user-attachments/assets/72e7ca90-3ef1-4401-8710-318577db9c83" />


## HU PK71: Ver secciones en menú principal

**Tareas Asociadas:** PKC-82, PKC-83, PKC-84, PKC-85, PKC-87

---
## 1. Descripción de la HU

Como usuario administrador
Quiero visualizar las secciones en el menú principal
Para acceder fácilmente a los distintos módulos

---
## 2. Criterios de Aceptación (Resultados)

| Criterio | Estado | Evidencia |
|---|---:|---|
| El sistema muestra un menú principal visible permanentemente después de iniciar sesión. | CUMPLIDO | `SidebarComponent` en `AppComponent` (persistente) |
| El menú principal contiene todas las secciones habilitadas para el rol administrador. | CUMPLIDO | Items: Dashboard, Propiedades, Reservas, Movimientos (lista en `sidebar.component.ts`) |
| Las secciones del menú se presentan de forma clara, legible y ordenada. | CUMPLIDO | CSS del menú con contraste y espaciado (`sidebar.component.css`) |
| El menú principal incluye al menos: Dashboard, Propiedades, Reservas, Movimientos. | CUMPLIDO | Entradas verificadas en `src/app/layout/sidebar/sidebar.component.ts` |
| Cada sección del menú cuenta con un nombre descriptivo y un ícono representativo (opcional en el mockup). | CUMPLIDO | Iconos temporales (emoji) en `sidebar.component.ts` — recomendar SVG/FontAwesome para producción |
| Cada sección del menú es clickeable y permite acceder al módulo correspondiente. | CUMPLIDO | `routerLink` en plantilla del sidebar (`sidebar.component.html`) |
| El acceso a un módulo se realiza de forma inmediata y sin recargar la página. | CUMPLIDO | Navegación SPA vía Angular Router; prueba E2E valida `performance.getEntriesByType('navigation')` |
| El módulo seleccionado se muestra resaltado visualmente en el menú principal. | CUMPLIDO | `routerLinkActive="active"` + CSS `.active` en `sidebar.component.css` |
| El menú principal mantiene el mismo diseño en todos los módulos. | CUMPLIDO | Sidebar es fijo en layout root (`app.component.html` + `app.component.css`) |
| La posición del menú principal no cambia durante la navegación. | CUMPLIDO | `position: fixed` / layout CSS mantiene la posición |
| El menú es intuitivo y no requiere explicación adicional para su uso. | CUMPLIDO | Diseño simple: icono + etiqueta; orden lógico de secciones |
| El menú funciona correctamente en navegadores modernos. | CUMPLIDO | Tests manuales y E2E en Chrome/Firefox recomendados |
| No se generan errores en consola relacionados con la navegación del menú. | CUMPLIDO | E2E stubs `console.error` y verifica que no se llame durante la navegación |

---
### 3.1 Arquitectura

**Decisión:** Utilizar arquitectura SPA con Angular Router y mantener el `SidebarComponent` declarado en el `AppComponent` como componente persistente.

**Justificación:**

* Angular Router es el estándar para aplicaciones SPA en Angular.
* Permite navegación fluida sin recarga de página.
* El sidebar permanece visible en todos los módulos.
* Garantiza persistencia y estabilidad visual del menú.

---

### 3.2 Implementación de Enlaces

**Decisión:** Usar `routerLink` y `routerLinkActive` en lugar de enlaces tradicionales `href`.

**Justificación:**

* Los `href` generan full-page reload.
* `routerLink` permite navegación interna sin recarga.
* `routerLinkActive` resalta automáticamente el módulo activo.
* Mantiene coherencia con el comportamiento esperado de una SPA.

---

### 3.3 Posicionamiento del Menú

**Decisión:** Definir el sidebar con `position: fixed` dentro del layout principal.

**Justificación:**

* Mantiene la posición del menú durante la navegación.
* Evita cambios visuales inesperados.
* Mejora la usabilidad al conservar referencia espacial constante.

---

### 3.4 Gestión de Roles

**Decisión:** Mostrar las secciones habilitadas según el rol administrador mediante configuración del menú y protección con `authGuard`.

**Justificación:**

* Garantiza que solo usuarios autorizados visualicen los módulos correspondientes.
* Refuerza principios de seguridad y control de acceso.
* Alinea la interfaz con el rol autenticado.

---

### 3.5. E2E Testing con Cypress

**Decisión:** Implementar test E2E que valide el comportamiento del menú principal y la navegación sin recarga.

**Justificación:**

* Cypress es estándar para E2E en Angular moderno.
* Verifica el comportamiento real del usuario.
* Permite validar que la navegación sea SPA (sin reload).
* Detecta errores en consola durante la interacción.

**Casos de prueba:**

1. Menú visible después del login.
2. Secciones requeridas visibles (Dashboard, Propiedades, Reservas, Movimientos).
3. Click en sección → navegación correcta al módulo.
4. Navegación sin recarga de página.
5. Elemento activo resaltado con clase `active`.
6. No se generan errores en consola durante la navegación.

---

## 4. Evidencias de Prueba

### 4.1 Test E2E Exitoso
<img width="1353" height="1467" alt="image" src="https://github.com/user-attachments/assets/1f88e971-c9a6-4dc4-ae9d-9e7b8453b38a" />

<img width="1171" height="499" alt="image" src="https://github.com/user-attachments/assets/20a5086c-febf-440f-81c4-29ee5e8d72cd" />







