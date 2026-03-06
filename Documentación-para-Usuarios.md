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


## HU PKC71: Ver secciones en menú principal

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
| El sistema muestra un menú principal visible permanentemente después de iniciar sesión. | CUMPLIDO | SidebarComponent en AppComponent (persistente) |
| El menú principal contiene todas las secciones habilitadas para el rol administrador. | CUMPLIDO | Items: Dashboard, Propiedades, Reservas, Movimientos (sidebar.component.ts) |
| Las secciones del menú se presentan de forma clara, legible y ordenada. | CUMPLIDO | CSS del menú con contraste y espaciado (sidebar.component.css) |
| El menú principal incluye al menos: Dashboard, Propiedades, Reservas, Movimientos. | CUMPLIDO | Entradas verificadas en sidebar.component.ts |
| Cada sección del menú cuenta con un nombre descriptivo y un ícono representativo  | CUMPLIDO | Iconos temporales en sidebar.component.ts  |
| Cada sección del menú es clickeable y permite acceder al módulo correspondiente. | CUMPLIDO | routerLink en plantilla del sidebar (sidebar.component.html) |
| El acceso a un módulo se realiza de forma inmediata y sin recargar la página. | CUMPLIDO | Navegación SPA vía Angular Router; prueba E2E valida performance.getEntriesByType('navigation') |
| El módulo seleccionado se muestra resaltado visualmente en el menú principal. | CUMPLIDO | routerLinkActive="active" + CSS .active en sidebar.component.css |
| El menú principal mantiene el mismo diseño en todos los módulos. | CUMPLIDO | Sidebar es fijo en layout root (app.component.html + app.component.css) |
| La posición del menú principal no cambia durante la navegación. | CUMPLIDO | position: fixed, es decir el layout CSS mantiene la posición |
| El menú es intuitivo y no requiere explicación adicional para su uso. | CUMPLIDO | Diseño simple de icono con etiqueta, orden lógico de secciones |
| El menú funciona correctamente en navegadores modernos. | CUMPLIDO | Tests manuales y E2E en Chrome recomendados |
| No se generan errores en consola relacionados con la navegación del menú. | CUMPLIDO | E2E stubs console.error y verifica que no se llame durante la navegación |

---
### 3.1 Arquitectura

**Decisión:** Utilizar arquitectura SPA con Angular Router y mantener el SidebarComponent declarado en el AppComponent como componente persistente.

**Justificación:**

* Angular Router es el estándar para aplicaciones SPA en Angular y permite navegación fluida sin recarga de página.
* El sidebar permanece visible en todos los módulos y hay persistencia en la app.

---

### 3.2 Implementación de Enlaces

**Decisión:** Usar routerLink y routerLinkActive en lugar de enlaces tradicionales `href`.

**Justificación:**

* Los `href` generan recargo de pagina
* routerLink permite navegación interna sin recarga y routerLinkActive resalta automáticamente el módulo activo.
* Mantiene coherencia con el comportamiento esperado de una SPA.

---

### 3.3 Posicionamiento del Menú

**Decisión:** Definir el sidebar con position: fixed dentro del layout principal.

**Justificación:**

* Mantiene la posición del menú durante la navegación.
* Mejora la usabilidad al conservar referencia espaciall.

---

### 3.4 Gestión de Roles

**Decisión:** Mostrar las secciones habilitadas según el rol administrador mediante configuración del menú y protección con authGuard.

**Justificación:**

* Garantiza que solo usuarios autorizados visualicen los módulos correspondientes.
* Refuerza principios de seguridad y control de acceso.

---

### 3.5. E2E Testing con Cypress

**Decisión:** Implementar test E2E que valide el comportamiento del menú principal y la navegación sin recarga.

**Justificación:**

* Cypress es estándar para E2E en Angular moderno y verifica el comportamiento del usuario en realidad.
* Permite validar que la navegación sea SPA sin recarga y detecta errores en la interaccion.

**Casos de prueba:**

1. Menú visible después del login.
2. Secciones requeridas visibles (Dashboard, Propiedades, Reservas, Movimientos).
3. Click en sección y navegación correcta al módulo.
4. Navegación sin recarga de página.
5. Elemento activo resaltado con clase active.
6. No se generan errores en consola durante la navegación.

---

## 4. Evidencias de Prueba

### 4.1 Test E2E Exitoso
<img width="1353" height="1467" alt="image" src="https://github.com/user-attachments/assets/1f88e971-c9a6-4dc4-ae9d-9e7b8453b38a" />

<img width="1171" height="499" alt="image" src="https://github.com/user-attachments/assets/20a5086c-febf-440f-81c4-29ee5e8d72cd" />



# HU PKC8: Registrar zonas del inmueble

**Tareas Asociadas:** PKC-92, PKC-93, PKC-94, PKC-95, PKC-97, PKC-100, PKC-103, PKC-104

---

## 1. Descripción de la HU

Como administrador de propiedades  
quiero registrar las zonas del inmueble  
para poder organizar correctamente los elementos del inventario dentro de cada propiedad.

---

## 2. Criterios de Aceptación

| # | Criterio | Estado | Evidencia |
|---|---|---:|---|
| CA-1 | Dado que el usuario está autenticado y accede a una propiedad, cuando selecciona la opción "Registrar zona", entonces puede crear una zona asociada a esa propiedad. |  CUMPLIDO | Endpoint POST `/propiedades/{id_propiedad}/zonas` implementado con `@jwt_required()` |
| CA-2 | El campo nombre de la zona es obligatorio y debe ser seleccionado de una lista predefinida. |  CUMPLIDO | `nombre_zona` es tipo Enum(ZonaPosible), no nullable en modelo Zona |
| CA-3 | No se permite registrar dos zonas con el mismo nombre dentro de una misma propiedad. |  FALTA| Agregar Validación en backend: IntegrityError capturado en POST de `zonasPropiedad.py` |
| CA-4 | Al guardar la zona, esta queda disponible para ser seleccionada al registrar elementos del inventario. |  CUMPLIDO | Relación `propiedad.zonas` y `zona.elementos` configurada en modelos |
| CA-5 | El sistema muestra un mensaje de confirmación al crear la zona exitosamente. |  CUMPLIDO | Respuesta 201 con zona creada retornada por endpoint POST |
| CA-6 | La zona existe de forma persistente en la base de datos. |  CUMPLIDO | Modelo `Zona` con `id_propiedad` FK, persistencia garantizada con SQLAlchemy |

---

## 3. Decisiones de Arquitectura

### 3.1 Backend - Estructura REST

**Decisión:** Implementar endpoint REST según patrón Flask-RESTful con protección JWT.

**Justificación:**
- Consistencia con arquitectura existente (movimiento, propiedad, reserva).
- Separación de responsabilidades: validación en schema, lógica en vista.
- Autenticación obligatoria con `@jwt_required()` para garantizar seguridad.
- Control de acceso: validar que el usuario autenticado sea propietario de la propiedad.

**Endpoint:**
```
POST /propiedades/{id_propiedad}/zonas
Content-Type: application/json

{
    "nombre_zona": "SALA",
    "descripcion": "Sala principal del inmueble"
}
```

**Respuestas:**
- `201 Created`: Zona creada exitosamente
- `400 Bad Request`: Validación fallida o nombre duplicado
- `401 Unauthorized`: Usuario no autenticado
- `404 Not Found`: Propiedad no existe

---

### 3.2 Frontend - Estructura Modular

**Decisión:** Crear módulo `zona` siguiendo patrón existente (propiedad, movimiento).

**Justificación:**
- Separación de responsabilidades clara.
- Facilita testing y mantenimiento.
- Escalabilidad para futuras funcionalidades de zonas.

**Estructura:**
```
src/app/zona/
├── zona.module.ts
├── zona.service.ts
├── zona.service.spec.ts
├── zona.ts (modelo)
├── zona-crear/
│   ├── zona-crear.component.ts
│   ├── zona-crear.component.html
│   ├── zona-crear.component.css
│   └── zona-crear.component.spec.ts
└── zona-lista/ (opcional para futuras versiones)
```

---

### 3.3 Componente ZonaCrear

**Ubicación:** Integrado en aplicación desde `propiedad-editar` o panel de detalles de propiedad.

**Funcionalidades:**
- Formulario reactivo con validación.
- Selector dropdown con zonas predefinidas (ZonaPosible).
- Campo opcional "descripción".
- Botones: Guardar, Cancelar.

**Flujo:**
1. Usuario navega a propiedad → detalle/edición
2. Selecciona "Agregar zona"
3. Se abre modal o formulario
4. Selecciona zona de dropdown
5. Ingresa descripción (opcional)
6. Hace clic en "Guardar"
7. Se llama a `ZonaService.crearZona(idPropiedad, zona)`
8. Backend retorna 201 con zona creada
9. Se muestra toast/alerta de éxito
10. Se actualiza lista de zonas en componente padre

---

### 3.4 Servicio (zona.service.ts)

**Método:** 
```typescript
crearZona(idPropiedad: number, zona: Zona): Observable<Zona> {
    return this.http.post<Zona>(
        `${this.apiUrl}/propiedades/${idPropiedad}/zonas`,
        zona
    );
}
```

**Manejo de errores:**
- Capturar HttpErrorResponse
- Si status 400: Usuario ve mensaje de validación
- Si status 401: Redirigir a login (interceptor)
- Si status 404: Mostrar error de propiedad no encontrada

---

### 3.5 Modelo Zona (TypeScript)

```typescript
export interface Zona {
    id?: number;
    nombre_zona: string; // Enum: SALA, COCINA, etc.
    descripcion?: string;
    id_propiedad: number;
}

export enum ZonaPosible {
    ENTRADA_PRINCIPAL = "ENTRADA_PRINCIPAL",
    SALA = "SALA",
    COMEDOR = "COMEDOR",
    COCINA = "COCINA",
    HABITACION_PRINCIPAL = "HABITACION_PRINCIPAL",
    HABITACION_SECUNDARIA = "HABITACION_SECUNDARIA",
    BANO_PRINCIPAL = "BANO_PRINCIPAL",
    BANO_SECUNDARIO = "BANO_SECUNDARIO",
    BALCON = "BALCON",
    TERRAZA = "TERRAZA",
    PATIO = "PATIO",
    JARDIN = "JARDIN",
    LAVANDERIA = "LAVANDERIA",
    ESTUDIO = "ESTUDIO",
    PARQUEADERO = "PARQUEADERO",
    BODEGA = "BODEGA",
    PASILLO = "PASILLO",
    ESCALERAS = "ESCALERAS"
}
```

---

## 4. Validaciones

### Backend (zonasPropiedad.py)

```python
#  Validación 1: Usuario autenticado
@jwt_required()

#  Validación 2: Propiedad existe y pertenece al usuario
resultado_buscar_propiedad = buscar_propiedad(id_propiedad, current_user.id)

#  Validación 3: Datos válidos según schema
zona = zona_schema.load(request.json, session=db.session)

#  Validación 4: No duplicados (IntegrityError)
db.session.commit()  # Si ya existe mismo nombre_zona para propiedad, falla
```

### Frontend (zona-crear.component.ts)

```typescript
//  Validación 1: nombre_zona es requerido
nombre_zona: ['', Validators.required]

//  Validación 2: descripción máximo 256 caracteres
descripcion: ['', Validators.maxLength(256)]

//  Validación 3: ID propiedad válido (siempre obtenido de ruta)
```

---

## 5. Testing

### 5.1 Pruebas Backend (pytest)

**Archivo:** `tests/zonas/test_crear_zona.py`

```python
def test_crear_zona_exitosa(client, headers, propiedad_id):
    """CA-1, CA-2, CA-4, CA-5: Crear zona con datos válidos"""
    payload = {
        "nombre_zona": "SALA",
        "descripcion": "Sala principal"
    }
    response = client.post(
        f'/propiedades/{propiedad_id}/zonas',
        json=payload,
        headers=headers
    )
    assert response.status_code == 201
    assert response.json['nombre_zona'] == "SALA"

def test_crear_zona_sin_autenticacion(client, propiedad_id):
    """CA-1: Rechazar sin token JWT"""
    response = client.post(f'/propiedades/{propiedad_id}/zonas', json={})
    assert response.status_code == 401

def test_crear_zona_duplicada(client, headers, propiedad_id):
    """CA-3: No permitir duplicados en misma propiedad"""
    payload = {"nombre_zona": "COCINA"}
    # Primera zona
    client.post(f'/propiedades/{propiedad_id}/zonas', json=payload, headers=headers)
    # Segunda zona con mismo nombre
    response = client.post(f'/propiedades/{propiedad_id}/zonas', json=payload, headers=headers)
    assert response.status_code == 400

def test_crear_zona_datos_invalidos(client, headers, propiedad_id):
    """CA-2: Rechazar nombre_zona vacío o inválido"""
    payload = {"nombre_zona": ""}
    response = client.post(
        f'/propiedades/{propiedad_id}/zonas',
        json=payload,
        headers=headers
    )
    assert response.status_code == 400
```

### 5.2 Pruebas E2E (Cypress)

**Archivo:** `cypress/e2e/zona-crear.cy.ts`

```typescript
describe('Zona - crear', () => {
  const propiedadId = 1;

  beforeEach(() => {
    cy.intercept('GET', '**/zonas-posibles', ['COCINA', 'SALA', 'HABITACION']).as('zonasPosibles');
    cy.intercept('POST', `**/propiedades/${propiedadId}/zonas`, {
      statusCode: 201,
      body: { id: 10, nombre_zona: 'COCINA', descripcion: 'Zona principal' }
    }).as('crearZona');

    cy.visit(`/propiedades/${propiedadId}/zona/crear`, {
      onBeforeLoad(win) {
        win.sessionStorage.setItem('token', 'token-prueba');
      }
    });

    cy.wait('@zonasPosibles');
  });

  it('muestra validación de requerido en zona', () => {
    cy.contains('button', 'Crear').should('be.disabled');
    cy.get('#nombre_zona').focus().blur();
    cy.contains('Contenido requerido').should('be.visible');
  });

  it('envía nombre_zona y descripcion al crear', () => {
    cy.get('#nombre_zona').select('COCINA');
    cy.get('#descripcion').type('Zona principal');
    cy.contains('button', 'Crear').click();

    cy.wait('@crearZona').its('request.body').should((body) => {
      expect(body).to.include({
        nombre_zona: 'COCINA',
        descripcion: 'Zona principal'
      });
    });
  });
});
```

---
## 4. Evidencias de Prueba

### 4.1 Test pytest Exitoso

<img width="1088" height="276" alt="pruebas_zonas" src="https://github.com/user-attachments/assets/b2a5dc39-84d1-4d29-9c7e-0bb06fd46486" />

---


# HU PKC9: Registrar elementos del inventario

**Tareas Asociadas:** PKC-90, PKC-91, PKC-98, PKC-99, PKC-101, PKC-102, PKC-105

---

## 1. Descripción de la HU

Como administrador de propiedades  
quiero registrar elementos del inventario asociados a una zona  
para llevar control de los bienes del inmueble.

---

## 2. Criterios de Aceptación

| # | Criterio | Estado | Evidencia |
|---|---|---:|---|
| CA-1 | Dado que el usuario está autenticado, cuando accede a una zona existente, puede registrar un elemento seleccionando propiedad y zona. |  CUMPLIDO | Endpoint POST `/zonas/{id_zona}/elementos` implementado con `@jwt_required()` |
| CA-2 | Los campos mínimos requeridos son: nombre del elemento, cantidad y zona. |  CUMPLIDO | `nombre_elemento` (String), `cantidad` (Integer, default=0), `id_zona` (FK) en modelo ElementoInventario |
| CA-3 | El campo descripción es opcional. |  CUMPLIDO | `descripcion` es nullable en modelo ElementoInventario |
| CA-4 | El sistema valida que el elemento quede asociado a una zona existente. |  CUMPLIDO | Validación en `VistaElementosInventario`: verifica zona existe y pertenece al usuario |
| CA-5 | Al guardar, el elemento aparece en el inventario de la propiedad (visible en listado de zona). |  CUMPLIDO | GET `/zonas/{id_zona}/elementos` retorna todos los elementos con respuesta 200 |
| CA-6 | El sistema valida que el usuario sea propietario de la propiedad a la cual pertenece la zona. |  CUMPLIDO | Verifica `propiedad.id_usuario == current_user.id` antes de permitir crear |
| CA-7 | Se registra la fecha de registro del elemento. |  CUMPLIDO | Campo `fecha_registro` DateTime se completa automáticamente en backend |

---

## 3. Decisiones de Arquitectura

### 3.1 Backend - Estructura REST

**Decisión:** Implementar endpoint REST según patrón Flask-RESTful con protección JWT y validación de propiedad del usuario.

**Justificación:**
- Consistencia con arquitectura existente (zona, propiedad, movimiento).
- Separación de responsabilidades: validación de acceso, esquema, lógica.
- Autenticación obligatoria con `@jwt_required()`.
- Control de acceso por propietario: usuario solo crea elementos en sus propiedades.
- Validación de integridad: zona debe existir y pertenecer a propiedad del usuario.

**Endpoints:**

```
POST /zonas/{id_zona}/elementos
Content-Type: application/json
Authorization: Bearer <token>

{
    "nombre_elemento": "Sofá beige",
    "descripcion": "Sofá de 3 puestos en buen estado",
    "cantidad": 1
}

Respuestas:
- 201 Created: Elemento creado
- 400 Bad Request: Validación fallida (nombre vacío, cantidad negativa, etc.)
- 403 Forbidden: Usuario no es propietario de la propiedad
- 404 Not Found: Zona no existe
- 401 Unauthorized: Token ausente o inválido
```

```
GET /zonas/{id_zona}/elementos
Authorization: Bearer <token>

Respuesta 200:
[
    {
        "id": 1,
        "nombre_elemento": "Sofá beige",
        "descripcion": "Sofá de 3 puestos en buen estado",
        "cantidad": 1,
        "fecha_registro": "2026-02-20T10:30:00",
        "id_zona": 5
    },
    ...
]
```

---

### 3.2 Frontend - Estructura Modular

**Decisión:** Crear módulo `elemento` dentro de `zona`, o módulo independiente siguiendo patrón existente.

**Justificación:**
- Escalabilidad: permite futuras operaciones CRUD sobre elementos.
- Separación clara entre componentes de zona y elemento.
- Facilita testing unitario y E2E.

**Estructura:**
```
src/app/elemento/
├── elemento.module.ts
├── elemento.service.ts
├── elemento.service.spec.ts
├── elemento.ts (modelo)
├── elemento-crear/
│   ├── elemento-crear.component.ts
│   ├── elemento-crear.component.html
│   ├── elemento-crear.component.css
│   └── elemento-crear.component.spec.ts
└── elemento-lista/
    ├── elemento-lista.component.ts
    ├── elemento-lista.component.html
    ├── elemento-lista.component.css
    └── elemento-lista.component.spec.ts
```

---

### 3.3 Componente ElementoCrear

**Ubicación:** Modal o formulario dentro de componente `ZonaDetalle` o integrado en `zona-crear`.

**Funcionalidades:**
- Formulario reactivo con validaciones en tiempo real.
- Campo nombre: requerido, máximo 128 caracteres.
- Campo cantidad: requerido, número entero >= 0.
- Campo descripción: opcional, máximo 256 caracteres.
- Obtiene `idZona` de parámetro de ruta.
- Botones: Guardar, Cancelar.

**Flujo:**
1. Usuario navega a detalle de zona
2. Selecciona "Agregar elemento"
3. Se abre modal/formulario
4. Completa nombre, cantidad, descripción (opcional)
5. Hace clic en "Guardar"
6. Se valida formulario en frontend
7. Si válido, se llama `ElementoService.crearElemento(idZona, elemento)`
8. Backend procesa y retorna 201 con elemento creado
9. Se cierra modal/formulario
10. Se actualiza lista de elementos en zona
11. Se muestra toast de confirmación

---

### 3.4 Servicio (elemento.service.ts)

**Métodos:**

```typescript
export class ElementoService {
    
    crearElemento(idZona: number, elemento: Elemento): Observable<Elemento> {
        return this.http.post<Elemento>(
            `${this.apiUrl}/zonas/${idZona}/elementos`,
            elemento
        );
    }

    obtenerElementosPorZona(idZona: number): Observable<Elemento[]> {
        return this.http.get<Elemento[]>(
            `${this.apiUrl}/zonas/${idZona}/elementos`
        );
    }
}
```

**Manejo de errores:**
- HttpErrorResponse 400: Mostrar mensaje de validación específico
- HttpErrorResponse 403: "No tienes permisos. Solo el propietario puede registrar elementos."
- HttpErrorResponse 404: "Zona no encontrada"
- HttpErrorResponse 401: Interceptor redirige a login

---

### 3.5 Modelo Elemento (TypeScript)

```typescript
export interface Elemento {
    id?: number;
    nombre_elemento: string;
    descripcion?: string;
    cantidad: number;
    fecha_registro?: Date;
    id_zona: number;
}
```

---

### 3.6 Backend - Modelo ElementoInventario (Python)

```python
class ElementoInventario(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    nombre_elemento = db.Column(db.String(128), nullable=False)
    descripcion = db.Column(db.String(256), nullable=True)
    cantidad = db.Column(db.Integer, nullable=False, default=0)
    fecha_registro = db.Column(db.DateTime, nullable=True)
    id_zona = db.Column(db.Integer, db.ForeignKey('zona.id'), nullable=False)
    zona = db.relationship('Zona', back_populates='elementos')
```

**Schema de Validación:**
```python
class ElementoInventarioSchema(SQLAlchemyAutoSchema):
    class Meta:
        model = ElementoInventario
        load_instance = True
    
    # Validaciones automáticas por SQLAlchemy
    # - nombre_elemento: requerido (no nullable)
    # - cantidad: requerido (default 0)
    # - id_zona: requerido (FK)
```

---

## 4. Validaciones

### Backend (elementosInventario.py)

```python
@jwt_required()
def post(self, id_zona):
    try:
        # Validación 1: Usuario autenticado
        # JWT header requerido
        
        #  Validación 2: Zona existe
        zona = db.session.execute(
            select(Zona).filter(Zona.id == id_zona)
        ).scalar_one_or_none()
        
        if not zona:
            return {'mensaje': 'Zona no encontrada'}, 404
        
        #  Validación 3: Usuario es propietario
        propiedad = db.session.execute(
            select(Propiedad).filter(
                Propiedad.id == zona.id_propiedad,
                Propiedad.id_usuario == current_user.id  # Solo propietarios
            )
        ).scalar_one_or_none()
        
        if not propiedad:
            return {'mensaje': 'No tienes permiso'}, 403
        
        #  Validación 4: Datos válidos según schema
        elemento = elemento_schema.load(request.json, session=db.session)
        elemento.id_zona = id_zona
        
        #  Validación 5: IntegrityError (validaciones DB)
        db.session.add(elemento)
        db.session.commit()
        
    except ValidationError as e:
        return e.messages, 400
    except exc.IntegrityError:
        db.session.rollback()
        return {'mensaje': 'Hubo un error creando el elemento'}, 400
    
    return elemento_schema.dump(elemento), 201
```

### Frontend (elemento-crear.component.ts)

```typescript
//  Validación 1: nombre_elemento requerido
nombre_elemento: ['', [
    Validators.required,
    Validators.maxLength(128)
]]

//  Validación 2: cantidad requerida, mayor o igual a 0
cantidad: [0, [
    Validators.required,
    Validators.min(0)
]]

// Validación 3: descripción máximo 256
descripcion: ['', Validators.maxLength(256)]

// Validación 4: ID zona obtenido de ruta (no editable)
this.idZona = +this.activatedRoute.snapshot.paramMap.get('id');
```

---

## 5. Testing

### 5.1 Pruebas Backend (pytest)

**Archivo:** `tests/elementos/test_crear_elementoInventario.py`

```python
class TestCrearElementoInventario:
    
    def test_crear_elemento_exitoso(self, client, headers, zona_id):
        """CA-1, CA-2, CA-5: Crear elemento con datos válidos"""
        payload = {
            "nombre_elemento": "Sofá beige",
            "descripcion": "Sofá 3 puestos",
            "cantidad": 1
        }
        response = client.post(
            f'/zonas/{zona_id}/elementos',
            json=payload,
            headers=headers
        )
        assert response.status_code == 201
        assert response.json['nombre_elemento'] == "Sofá beige"
        assert response.json['cantidad'] == 1
        assert 'fecha_registro' in response.json

    def test_crear_elemento_sin_autenticacion(self, client, zona_id):
        """CA-1: Rechazar sin token JWT"""
        response = client.post(f'/zonas/{zona_id}/elementos', json={})
        assert response.status_code == 401

    def test_crear_elemento_zona_no_existe(self, client, headers):
        """Rechazar si zona no existe"""
        response = client.post(
            '/zonas/9999/elementos',
            json={"nombre_elemento": "Sofá", "cantidad": 1},
            headers=headers
        )
        assert response.status_code == 404

    def test_crear_elemento_sin_permiso(self, client, headers_otro_usuario, zona_id):
        """CA-6: Rechazar si usuario no es propietario"""
        payload = {
            "nombre_elemento": "Sofá",
            "cantidad": 1
        }
        response = client.post(
            f'/zonas/{zona_id}/elementos',
            json=payload,
            headers=headers_otro_usuario
        )
        assert response.status_code == 403

    def test_crear_elemento_nombre_obligatorio(self, client, headers, zona_id):
        """CA-2: nombre_elemento obligatorio"""
        payload = {
            "descripcion": "Sin nombre",
            "cantidad": 1
        }
        response = client.post(
            f'/zonas/{zona_id}/elementos',
            json=payload,
            headers=headers
        )
        assert response.status_code == 400

    def test_crear_elemento_cantidad_obligatoria(self, client, headers, zona_id):
        """CA-2: cantidad obligatoria"""
        payload = {
            "nombre_elemento": "Sofá",
            "descripcion": "Sin cantidad"
        }
        response = client.post(
            f'/zonas/{zona_id}/elementos',
            json=payload,
            headers=headers
        )
        assert response.status_code == 400 or response.json['cantidad']

    def test_crear_elemento_descripcion_opcional(self, client, headers, zona_id):
        """CA-3: descripción es opcional"""
        payload = {
            "nombre_elemento": "Sofá",
            "cantidad": 1
        }
        response = client.post(
            f'/zonas/{zona_id}/elementos',
            json=payload,
            headers=headers
        )
        assert response.status_code == 201
        assert 'descripcion' in response.json

    def test_obtener_elementos_por_zona(self, client, headers, zona_id):
        """CA-5: Listar elementos de zona"""
        # Crear elemento
        client.post(
            f'/zonas/{zona_id}/elementos',
            json={"nombre_elemento": "Sofá", "cantidad": 1},
            headers=headers
        )
        # Obtener lista
        response = client.get(f'/zonas/{zona_id}/elementos', headers=headers)
        assert response.status_code == 200
        assert len(response.json) >= 1
        assert response.json[0]['nombre_elemento'] == "Sofá"
```

### 5.2 Pruebas E2E (Cypress)

**Archivo:** `cypress/e2e/elemento-crear.cy.ts`

```typescript
describe('Elemento Zona - crear', () => {
  const propiedadId = 1;

  beforeEach(() => {
    cy.intercept('GET', `**/propiedades/${propiedadId}/zonas`, {
      statusCode: 200,
      body: [
        { id: 5, nombre_zona: 'COCINA' },
        { id: 6, nombre_zona: 'SALA' }
      ]
    }).as('zonasPropiedad');

    cy.intercept('POST', '**/zonas/*/elementos', {
      statusCode: 201,
      body: { id: 50 }
    }).as('crearElementoZona');

    cy.visit(`/propiedades/${propiedadId}/elemento-zona/crear`, {
      onBeforeLoad(win) {
        win.sessionStorage.setItem('token', 'token-prueba');
      }
    });

    cy.wait('@zonasPropiedad');
  });

  it('requiere fecha_registro para habilitar crear', () => {
    cy.get('#id_zona').select('COCINA');
    cy.get('#nombre_elemento').type('Horno Microondas');
    cy.get('#cantidad').clear().type('1');
    cy.contains('button', 'Crear').should('be.disabled');

    cy.get('#fecha_registro').focus().blur();
    cy.contains('Contenido requerido').should('be.visible');
  });

  it('envía payload esperado por backend', () => {
    cy.get('#id_zona').select('COCINA');
    cy.get('#nombre_elemento').type('Horno Microondas');
    cy.get('#descripcion').type('Elemento de cocina');
    cy.get('#cantidad').clear().type('1');
    cy.get('#fecha_registro').type('2023-01-06T15:00');

    cy.contains('button', 'Crear').click();

    cy.wait('@crearElementoZona').then(({ request }) => {
      const expectedIsoDate = new Date('2023-01-06T15:00').toISOString();

      expect(request.url).to.match(/\/zonas\/5\/elementos$/);
      expect(request.body).to.include({
        nombre_elemento: 'Horno Microondas',
        descripcion: 'Elemento de cocina',
        cantidad: 1
      });
      expect(request.body.fecha_registro).to.eq(expectedIsoDate);
      expect(request.body).to.not.have.property('id_zona');
    });
  });
});
```
---
## 4. Evidencias de Prueba

### 4.1 Test pytest Exitoso

<img width="1088" height="257" alt="pruebas_elementos" src="https://github.com/user-attachments/assets/2e4ec1c6-0f78-4f23-b87d-eb99e08c10d3" />

---

# Documentación Sprint 2
# HU-24 y HU-25: Vistas de Ingresos y Egresos por Propiedad

Se implementaron dos nuevas vistas de reporte financiero que permiten al usuario consultar ingresos y egresos de sus propiedades. Las vistas incluyen filtrado por mes y año, visualización de totales y cantidad de movimientos, e integración con el menú de navegación lateral.

## Arquitectura Técnica

### 1. Servicio: IngresoEgresoService
**Ubicación**: `src/app/movimiento/ingreso-egreso.service.ts`

**Responsabilidades**:
- Consumir endpoints `/propiedades/{id}/ingresos` y `/propiedades/{id}/egresos`
- Aceptar parámetros opcionales de mes y año
- Retornar Observable<IngresoEgresoResponse>

**Métodos**:
```typescript
obtenerIngresos(idPropiedad: number, mes?: number, anio?: number): Observable<IngresoEgresoResponse>
obtenerEgresos(idPropiedad: number, mes?: number, anio?: number): Observable<IngresoEgresoResponse>
```

**Interfaz IngresoEgresoResponse**:
```typescript
interface IngresoEgresoResponse {
  ingresos?: any[];
  egresos?: any[];
  total: number;
  cantidad: number;
}
```

### 2. Componentes

#### IngresoListaComponent
**Ubicación**: `src/app/movimiento/ingreso-lista/`

**Funcionalidades**:
- Carga ingresos de la propiedad seleccionada
- Filtros de mes y año con onChange automático
- Inicializa con mes y año actuales
- Muestra tarjeta de resumen (color verde para ingresos)
- Tabla con columnas: Fecha, Concepto, Valor
- Mensaje de "sin resultados" cuando no hay datos
- Botón "Volver" que regresa a propiedades
- TrackBy para optimización de *ngFor

**Ciclo de vida**:
1. ngOnInit: obtiene ID de propiedad de ruta, guarda en sessionStorage (activePropiedadId), carga ingresos
2. cambiarMes/cambiarAnio: vuelve a cargar con nuevos filtros
3. Manejo de errores con toast notifications

#### EgresoListaComponent
**Ubicación**: `src/app/movimiento/egreso-lista/`

**Funcionalidades**:
- Idénticas a IngresoListaComponent pero para egresos
- Tarjeta de resumen en color rojo
- Misma estructura de tabla y filtros

### 3. Enrutamiento

**Rutas agregadas en app.routes.ts**:
```typescript
{ 
  path: 'propiedades/:id/ingresos', 
  loadComponent: () => import('./movimiento/ingreso-lista/ingreso-lista.component').then(m => m.IngresoListaComponent),
  canActivate: [authGuard],
  pathMatch: 'full'
},
{ 
  path: 'propiedades/:id/egresos', 
  loadComponent: () => import('./movimiento/egreso-lista/egreso-lista.component').then(m => m.EgresoListaComponent),
  canActivate: [authGuard],
  pathMatch: 'full'
},
```

**Características**:
- Lazy loading de componentes
- Protección con authGuard
- Rutas dinámicas con parámetro `:id` para ID de propiedad

### 4. Integración en Sidebar

**Cambios en sidebar.component.ts**:
```typescript
get ingresosLink(): string[] | null {
  return this.activePropiedadId ? ['/propiedades', String(this.activePropiedadId), 'ingresos'] : null;
}

get egresosLink(): string[] | null {
  return this.activePropiedadId ? ['/propiedades', String(this.activePropiedadId), 'egresos'] : null;
}
```

## URLs de Endpoints

### Ingresos
```
GET /propiedades/{id_propiedad}/ingresos?mes=X&anio=Y
```
- Parámetros opcionales: mes (1-12), anio
- Respuesta: { ingresos: [...], total: number, cantidad: number }

### Egresos
```
GET /propiedades/{id_propiedad}/egresos?mes=X&anio=Y
```
- Parámetros opcionales: mes (1-12), anio
- Respuesta: { egresos: [...], total: number, cantidad: number }

## Evidencia de Prueba

### Test pytest Exitoso Backend HU 24


<img width="1610" height="562" alt="image" src="https://github.com/user-attachments/assets/b8420b7c-0d97-45fd-8aaa-b59253dcdd6f" />
<img width="1464" height="102" alt="image" src="https://github.com/user-attachments/assets/c04e4981-0cd9-4bb6-a06e-37f512e563d9" />

### Test Frontend E2E 
<img width="1308" height="449" alt="image" src="https://github.com/user-attachments/assets/2e1dcd22-a98e-4dc8-97a2-13e0db807d44" />


### Test pytest Exitoso Backend HU 25


<img width="1624" height="458" alt="image" src="https://github.com/user-attachments/assets/b52cee71-8fa6-4f09-8b85-fa073d8e3976" />
<img width="1601" height="143" alt="image" src="https://github.com/user-attachments/assets/71928326-9bc0-4318-b6af-89ee25479f87" />

### Test Frontend E2E 
<img width="1308" height="449" alt="image" src="https://github.com/user-attachments/assets/a262a0ac-7e9c-4b7c-80b8-8120413a7ee0" />

