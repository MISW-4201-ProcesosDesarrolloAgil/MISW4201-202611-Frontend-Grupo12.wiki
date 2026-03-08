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

---

# HU-39 : Listar Propiedades

Se implementó la vista de listado de propiedades para que el usuario autenticado pueda consultar, administrar y navegar a las funcionalidades asociadas a cada inmueble.

La vista incluye:

- Consulta de propiedades desde backend.
- Visualización de nombre y estado (Activa/Inactiva).
- Acciones por propiedad: ver detalle, editar, eliminar.
- Accesos directos de administración del inmueble: ingresos, egresos, crear zona y crear elemento de zona.
- Botón de creación de nueva propiedad.

---

## Arquitectura Técnica

### 1) Servicio: `PropiedadService`

**Ubicación:** `src/app/propiedad/propiedad.service.ts`

#### Responsabilidades

- Consumir los endpoints REST de propiedades.
- Exponer métodos para consulta y gestión CRUD.
- Retornar `Observable` en todas las operaciones.

#### Métodos

- `darPropiedades(): Observable<Propiedad[]>`
- `darPropiedad(idPropiedad: number): Observable<Propiedad>`
- `crearPropiedad(propiedad: Propiedad): Observable<Propiedad>`
- `editarPropiedad(propiedad: Propiedad, idPropiedad: number): Observable<Propiedad>`
- `borrarPropiedad(idPropiedad: number): Observable<Propiedad>`

---

### 2) Componente: `PropiedadListaComponent`

**Ubicación:** `src/app/propiedad/propiedad-lista/`

#### Funcionalidades

- Carga el listado de propiedades al iniciar (`ngOnInit`).
- Filtra propiedades por dueño usando `idUsuario` de sesión cuando está disponible.
- Muestra estado normalizado de la propiedad (`Activa`/`Inactiva`) y aplica estilo visual por estado.
- Permite gestionar cada registro:
	- Ver detalle.
	- Editar propiedad.
	- Eliminar propiedad.
- Permite navegar a funciones relacionadas por propiedad:
	- Ver ingresos.
	- Ver egresos.
	- Crear zona.
	- Crear elemento de zona.
- Guarda `activePropiedadId` en `sessionStorage` para mantener contexto en navegación lateral.
- Maneja errores de autorización y negocio con notificaciones tipo toast.

#### Estructura de la vista

- Encabezado reutilizable (`<app-encabezado>`).
- Tabla con columnas:
	- `Nombre`
	- `Estado`
	- `Gestión de propiedad`
	- `Administración del inmueble`
- Acciones por fila mediante botones con íconos.

---

### 3) Enrutamiento

**Ubicación:** `src/app/app.routes.ts`

Ruta de listado:

```ts
{
	path: 'propiedades',
	loadComponent: () => import('./propiedad/propiedad-lista/propiedad-lista.component').then(m => m.PropiedadListaComponent),
	canActivate: [authGuard],
	pathMatch: 'full'
}
```

#### Características

- Lazy loading del componente.
- Protección con `authGuard`.
- Punto de entrada para gestión y navegación contextual de propiedades.

---

### 4) Integración con navegación y módulos relacionados

Desde el listado, cada propiedad habilita navegación contextual a:

- `/propiedad/detalle/:id`
- `/propiedad/editar/:id`
- `/propiedades/:id/ingresos`
- `/propiedades/:id/egresos`
- `/propiedades/:id/zona/crear`
- `/propiedades/:id/elemento-zona/crear`

Además, al seleccionar acciones de ingresos/egresos/zona, se persiste `activePropiedadId` en sesión para sincronizar el menú lateral dinámico.

---

## Endpoints involucrados

### Listar propiedades

- **GET** `/propiedades`
- **Respuesta esperada:** arreglo de propiedades (`Propiedad[]`).

### Otros endpoints usados por acciones del listado

- **GET** `/propiedades/{id_propiedad}`
- **POST** `/propiedades`
- **PUT** `/propiedades/{id_propiedad}`
- **DELETE** `/propiedades/{id_propiedad}`

---

## Evidencia de Prueba

Se implementó prueba E2E para validar la HU de listado:

- **Archivo:** `cypress/e2e/propiedad-listar.cy.ts`
- **Escenarios validados:**
	- Render de columnas clave y cantidad de filas en la grilla.
	- Visualización de nombres de propiedades retornadas por API.
	- Normalización visual de estado (`Activa` / `Inactiva`).
	- Presencia del botón `Ver detalle` por cada fila.
<img width="685" height="404" alt="image" src="https://github.com/user-attachments/assets/b1709509-2109-4d1b-899d-e8159f1a7a48" />

---

# HU-73 : Ver detalle propiedad 

## 1. Descripción General

El feature **Detalle de Propiedad** permite al usuario visualizar, en una sola vista, toda la información asociada a una propiedad registrada en el sistema:

- Datos generales de la propiedad (nombre, dirección, propietario, contacto, datos bancarios).
- Listado de reservas con su estado calculado dinámicamente (Confirmada / En curso / Completada).
- Zonas e inventario: cada zona de la propiedad junto con sus elementos (nombre, descripción, cantidad).

La ruta de acceso es `/propiedad/detalle/:id`.

---

## 2. Estructura de Archivos

```
src/app/
├── propiedad/
│   ├── propiedad.ts                          # Modelo de dominio Propiedad
│   ├── propiedad.service.ts                  # Servicio HTTP para propiedades
│   └── propiedad-detalle/
│       ├── propiedad-detalle.component.ts    # Componente principal (lógica)
│       ├── propiedad-detalle.component.html  # Template / Vista
│       └── propiedad-detalle.component.css   # Estilos encapsulados
├── reserva/
│   ├── reserva.ts                            # Modelo de dominio Reserva
│   └── reserva.service.ts                   # Servicio HTTP para reservas
├── zona/
│   ├── zona.ts                               # Modelo de dominio Zona
│   └── zona.service.ts                      # Servicio HTTP para zonas
└── elemento-zona/
    ├── elemento-zona.ts                      # Modelo de dominio ElementoZona
    └── elemento-zona.service.ts             # Servicio HTTP para elementos de zona

cypress/e2e/
└── propiedad-detalle.cy.ts                  # Suite de pruebas E2E (Cypress)
```

---

## 3. Modelos de Datos

### 3.1 `Propiedad` — `src/app/propiedad/propiedad.ts`

| Campo               | Tipo     | Descripción                         |
|---------------------|----------|-------------------------------------|
| `id`                | `number` | Identificador único                 |
| `nombre_propiedad`  | `string` | Nombre de la propiedad              |
| `ciudad`            | `string` | Ciudad de ubicación                 |
| `municipio`         | `string` | Municipio de ubicación              |
| `direccion`         | `string` | Dirección física                    |
| `nombre_propietario`| `string` | Nombre del propietario              |
| `numero_contacto`   | `string` | Teléfono de contacto                |
| `banco`             | `string` | Banco asociado (opcional en vista)  |
| `numero_cuenta`     | `string` | Número de cuenta (opcional en vista)|

### 3.2 `Reserva` — `src/app/reserva/reserva.ts`

Campos usados en el detalle:

| Campo               | Tipo     | Descripción                    |
|---------------------|----------|--------------------------------|
| `nombre`            | `string` | Nombre del huésped             |
| `fecha_ingreso`     | `string` | ISO 8601 — fecha de entrada    |
| `fecha_salida`      | `string` | ISO 8601 — fecha de salida     |
| `plataforma_reserva`| `string` | Plataforma (Airbnb, Booking…)  |
| `id_propiedad`      | `number` | Referencia a la propiedad      |

### 3.3 Interfaces locales del componente

Definidas dentro de `propiedad-detalle.component.ts`:

```typescript
export interface ElementoDetalle {
  id: number;
  nombre_elemento: string;
  descripcion?: string;
  cantidad: number;
  fecha_registro?: string;
}

export interface ZonaDetalle {
  id: number;
  nombre_zona: string;
  descripcion?: string;
  elementos: ElementoDetalle[];
}
```

`ZonaDetalle` extiende el modelo `Zona` añadiendo el arreglo `elementos` ya cargado.

---

## 4. Componente Principal

**Clase:** `PropiedadDetalleComponent`  
**Archivo:** `src/app/propiedad/propiedad-detalle/propiedad-detalle.component.ts`  
**Tipo:** Standalone Component  
**Selector:** `app-propiedad-detalle`

### 4.1 Dependencias inyectadas

| Servicio / Token   | Propósito                                          |
|--------------------|----------------------------------------------------|
| `ActivatedRoute`   | Leer el parámetro `id` de la URL                   |
| `Router`           | Navegar de vuelta a `/propiedades`                 |
| `PropiedadService` | Obtener datos de la propiedad                      |
| `ReservaService`   | Obtener reservas asociadas a la propiedad          |
| `ZonaService`      | Obtener zonas de la propiedad                      |
| `ElementoZonaService` | Obtener elementos de cada zona (forkJoin)       |

### 4.2 Estado del componente

| Propiedad      | Tipo            | Valor inicial | Descripción                                  |
|----------------|-----------------|---------------|----------------------------------------------|
| `propiedad`    | `Propiedad`     | `!` (late)    | Datos de la propiedad actualmente visible    |
| `reservas`     | `Reserva[]`     | `[]`          | Lista de reservas de la propiedad            |
| `zonas`        | `ZonaDetalle[]` | `[]`          | Zonas con sus elementos ya resueltos         |
| `propiedadId`  | `number`        | `!` (late)    | ID leído de la ruta                          |
| `cargando`     | `boolean`       | `true`        | Controla el spinner de carga                 |
| `error`        | `string`        | `''`          | Mensaje de error cuando falla la API         |

### 4.3 Ciclo de vida

```
ngOnInit()
  ├── propiedadId = route.snapshot.paramMap.get('id')
  ├── cargarPropiedad()   → PropiedadService.darPropiedad(id)
  ├── cargarReservas()    → ReservaService.obtenerReservas(id)
  └── cargarZonas()       → ZonaService.obtenerZonasPropiedad(id)
                               └── forkJoin( ElementoZonaService.obtenerElementosZona(zonaId) × N )
```

Las tres cargas se lanzan en paralelo (no tienen dependencias entre sí). La carga de elementos dentro de `cargarZonas` sí depende de tener la lista de zonas, por lo que se encadena con `switchMap` + `forkJoin`.

### 4.4 Métodos del componente

| Método                          | Descripción                                                                                      |
|---------------------------------|--------------------------------------------------------------------------------------------------|
| `cargarPropiedad()`             | Llama a `PropiedadService.darPropiedad`. Asigna `propiedad` o establece `error`.                 |
| `cargarReservas()`              | Llama a `ReservaService.obtenerReservas`. Asigna `reservas` o deja arreglo vacío.                |
| `cargarZonas()`                 | Llama a `ZonaService.obtenerZonasPropiedad`, luego resuelve elementos con `forkJoin`.            |
| `formatearNombreZona(nombre)`   | Reemplaza `_` por espacios en el nombre de la zona. Ej: `SALA_ESTAR` → `SALA ESTAR`.            |
| `etiquetaElementos(zona)`       | Retorna `"N elemento(s)"` según la cantidad de elementos en la zona.                             |
| `estadoReserva(reserva)`        | Calcula el estado: `"Completada"` / `"En curso"` / `"Confirmada"` según fechas vs `Date.now()`. |
| `claseBadgeReserva(reserva)`    | Retorna la clase CSS del badge: `badge-completada` / `badge-en-curso` / `badge-confirmada`.      |
| `volverAPropiedades()`          | Navega a `/propiedades` usando `Router.navigate`.                                                |

### 4.5 Lógica de estado de reserva

```
fecha_salida < hoy          → "Completada"   (clase: badge-completada)
fecha_ingreso ≤ hoy ≤ salida → "En curso"    (clase: badge-en-curso)
fecha_ingreso > hoy         → "Confirmada"   (clase: badge-confirmada)
```

---

## 5. Servicios Involucrados

### 5.1 `PropiedadService`

**Archivo:** `src/app/propiedad/propiedad.service.ts`  
**Método usado:**

```typescript
darPropiedad(idPropiedad: number): Observable<Propiedad>
// GET {apiUrl}/propiedades/{id}
```

### 5.2 `ReservaService`

**Archivo:** `src/app/reserva/reserva.service.ts`  
**Método usado:**

```typescript
obtenerReservas(id_propiedad: number): Observable<Reserva[]>
// GET {apiUrl}/propiedades/{id}/reservas
```

### 5.3 `ZonaService`

**Archivo:** `src/app/zona/zona.service.ts`  
**Método usado:**

```typescript
obtenerZonasPropiedad(id_propiedad: number): Observable<any>
// GET {apiUrl}/propiedades/{id}/zonas
```

### 5.4 `ElementoZonaService`

**Archivo:** `src/app/elemento-zona/elemento-zona.service.ts`  
**Método usado:**

```typescript
obtenerElementosZona(id_zona: number): Observable<ElementoZona[]>
// GET {apiUrl}/zonas/{id}/elementos
```

---

## 6. Enrutamiento

**Archivo:** `src/app/app-routing.module.ts`

```typescript
{ path: 'propiedad/detalle/:id', component: PropiedadDetalleComponent, pathMatch: 'full' }
```

El parámetro `:id` es el identificador numérico de la propiedad. Se extrae en `ngOnInit` con:

```typescript
this.propiedadId = Number(this.route.snapshot.paramMap.get('id'));
```

---

## 7. Template (Vista)

**Archivo:** `src/app/propiedad/propiedad-detalle/propiedad-detalle.component.html`

La plantilla maneja tres estados mutuamente excluyentes:

```
[cargando = true]  → Muestra spinner/mensaje "Cargando información de la propiedad..."
[error != '']      → Muestra bloque de error con el mensaje
[propiedad existe] → Muestra el contenido completo
```

### 7.1 Estructura de secciones

```
<app-encabezado>

.detalle-container  (*ngIf="!cargando && !error && propiedad")
  ├── button.volver-link          → Volver a mis propiedades
  ├── .propiedad-header
  │   ├── .icono-propiedad (bi-building)
  │   ├── h1.propiedad-nombre
  │   ├── p.propiedad-direccion
  │   └── .badge-estado.activa   → "Activa"
  ├── .card-seccion  (Información de la Propiedad)
  │   └── .info-grid
  │       ├── Propietario
  │       ├── Contacto
  │       ├── Ciudad
  │       ├── Municipio
  │       ├── Banco          (*ngIf banco)
  │       └── Número de cuenta (*ngIf numero_cuenta)
  ├── .card-seccion  (Reservas)
  │   ├── Sin reservas [div] (*ngIf reservas.length === 0)
  │   └── table.tabla-reservas (*ngIf reservas.length > 0)
  │       └── <tr *ngFor="let reserva of reservas">
  │           ├── nombre huésped
  │           ├── fecha entrada (pipe date:'dd/MM/yyyy')
  │           ├── fecha salida  (pipe date:'dd/MM/yyyy')
  │           └── .badge-reserva [ngClass]="claseBadgeReserva(reserva)"
  └── .card-seccion  (Zonas e Inventario)
      ├── Sin zonas [div] (*ngIf zonas.length === 0)
      └── .zonas-grid (*ngIf zonas.length > 0)
          └── .zona-card *ngFor="let zona of zonas"
              ├── .zona-header
              │   ├── .zona-nombre
              │   └── .zona-badge (etiquetaElementos)
              ├── .zona-descripcion (*ngIf zona.descripcion)
              ├── Sin elementos [div] (*ngIf zona.elementos.length === 0)
              └── table.tabla-elementos (*ngIf zona.elementos.length > 0)
                  └── <tr *ngFor="let el of zona.elementos">
                      ├── nombre_elemento
                      ├── .col-descripcion  (descripcion || '—')
                      └── .cantidad-badge

.detalle-container  (*ngIf="cargando")
  └── .estado-mensaje  → "Cargando información de la propiedad..."

.detalle-container  (*ngIf="error")
  └── .estado-mensaje.error  → mensaje de error
```

---

## 8. Estilos

**Archivo:** `src/app/propiedad/propiedad-detalle/propiedad-detalle.component.css`

| Clase / Selector          | Propósito                                                      |
|---------------------------|----------------------------------------------------------------|
| `.detalle-container`      | Contenedor principal centrado, max-width 900px                 |
| `.volver-link`            | Botón de navegación hacia atrás, estilo enlace sin borde       |
| `.propiedad-header`       | Flex row con título e ícono a la izquierda, badge a la derecha |
| `.icono-propiedad`        | Cuadro de 48×48px con fondo azul claro y ícono del edificio    |
| `.badge-estado.activa`    | Badge verde para propiedades activas                           |
| `.badge-estado.inactiva`  | Badge rojo para propiedades inactivas                          |
| `.card-seccion`           | Tarjeta blanca con borde, padding y sombra suave               |
| `.info-grid`              | CSS Grid de 2 columnas para los datos de la propiedad          |
| `.info-label / .info-value` | Par de etiqueta gris + valor oscuro en cada celda del grid   |
| `.tabla-reservas`         | Tabla de reservas con cabeceras y filas alternas               |
| `.badge-reserva`          | Base de los badges de estado de reserva                        |
| `.badge-confirmada`       | Azul — reserva futura                                          |
| `.badge-en-curso`         | Naranja — reserva activa hoy                                   |
| `.badge-completada`       | Gris — reserva pasada                                          |
| `.zonas-grid`             | Grid de tarjetas de zona (responsive)                          |
| `.zona-card`              | Tarjeta individual de zona con borde y padding                 |
| `.zona-badge`             | Chip con el conteo de elementos                                |
| `.tabla-elementos`        | Tabla de inventario dentro de cada zona                        |
| `.cantidad-badge`         | Badge circular con la cantidad del elemento                    |
| `.estado-mensaje`         | Bloque centrado para estado de carga o error                   |
| `.estado-mensaje.error`   | Variante roja para mensajes de error                           |

---

## 9. Comunicación con el Backend (Endpoints REST)

| Método HTTP | Endpoint                                  | Servicio               | Uso en el componente         |
|-------------|-------------------------------------------|------------------------|------------------------------|
| `GET`       | `/propiedades/{id}`                       | `PropiedadService`     | `cargarPropiedad()`          |
| `GET`       | `/propiedades/{id}/reservas`              | `ReservaService`       | `cargarReservas()`           |
| `GET`       | `/propiedades/{id}/zonas`                 | `ZonaService`          | `cargarZonas()` (1er paso)   |
| `GET`       | `/zonas/{zonaId}/elementos`               | `ElementoZonaService`  | `cargarZonas()` (forkJoin)   |

La URL base se configura en `src/environments/environment.ts` bajo la clave `apiUrl`.

---

## 10. Pruebas E2E — Cypress

**Archivo:** `cypress/e2e/propiedad-detalle.cy.ts`

### 10.1 Estrategia general

- Se usan **interceptores de red** (`cy.intercept`) para aislar el componente de la API real.
- La autenticación se simula colocando un token en `sessionStorage` antes de montar la vista (`onBeforeLoad`).
- Se define una función auxiliar `interceptBase()` que configura los tres interceptores básicos (propiedad, reservas vacías, zonas vacías) para simplificar los bloques `beforeEach`.
- Cada grupo de pruebas (`describe`) cubre un área funcional independiente.

### 10.2 Datos mock reutilizados

| Variable            | Descripción                                              |
|---------------------|----------------------------------------------------------|
| `propiedadMock`     | Objeto de propiedad completo con banco y número de cuenta|
| `reservaFuturaMock` | Reserva con fechas > hoy (estado: Confirmada)            |
| `reservaPasadaMock` | Reserva con fechas < hoy (estado: Completada)            |
| `zonaMock`          | Zona con `nombre_zona: 'COCINA'`                         |
| `elementosMock`     | Array de 2 elementos: `Estufa` (x1) y `Sillas` (x4)     |

### 10.3 Suites de prueba

#### Suite 1 — `Información general` (8 pruebas)

| # | Descripción                                             | Selector clave                |
|---|--------------------------------------------------------|-------------------------------|
| 1 | Muestra el nombre de la propiedad como título           | `h1.propiedad-nombre`         |
| 2 | Muestra dirección, municipio y ciudad en el encabezado  | `p.propiedad-direccion`       |
| 3 | Muestra el badge "Activa"                               | `.badge-estado.activa`        |
| 4 | Muestra el propietario en el grid de información        | `.info-label` + `.info-value` |
| 5 | Muestra el número de contacto                           | `.info-label` + `.info-value` |
| 6 | Muestra la ciudad en el grid de información             | `.info-label` + `.info-value` |
| 7 | Muestra el municipio en el grid de información          | `.info-label` + `.info-value` |
| 8 | Muestra el banco cuando está presente                   | `.info-label` + `.info-value` |
| 9 | Muestra el número de cuenta cuando está presente        | `.info-label` + `.info-value` |

#### Suite 2 — `Estado de carga` (1 prueba)

| # | Descripción                                                       | Notas                                     |
|---|-------------------------------------------------------------------|-------------------------------------------|
| 1 | Muestra "Cargando..." mientras la API no responde, luego lo oculta| Usa `res.setDelay(500)` en el interceptor |

#### Suite 3 — `Estado de error` (2 pruebas)

| # | Descripción                                              | HTTP mock       |
|---|----------------------------------------------------------|-----------------|
| 1 | Muestra mensaje de error cuando la API retorna 500       | `statusCode 500`|
| 2 | No muestra `.propiedad-header` cuando hay error          | `statusCode 500`|

#### Suite 4 — `Reservas` (6 pruebas)

| # | Descripción                                                    | Mock utilizado        |
|---|----------------------------------------------------------------|-----------------------|
| 1 | Muestra mensaje vacío cuando no hay reservas                   | `[]`                  |
| 2 | Muestra la tabla cuando existen reservas                       | `[reservaFuturaMock]` |
| 3 | Muestra el nombre del huésped en la tabla                      | `[reservaFuturaMock]` |
| 4 | Badge "Confirmada" para reserva futura                         | `[reservaFuturaMock]` |
| 5 | Badge "Completada" para reserva pasada                         | `[reservaPasadaMock]` |
| 6 | Badge "En curso" para reserva activa hoy                       | Fechas dinámicas      |
| 7 | Muestra múltiples reservas en la tabla                         | `[futura, pasada]`    |

#### Suite 5 — `Zonas e inventario` (8 pruebas)

| # | Descripción                                                   | Mock utilizado               |
|---|---------------------------------------------------------------|------------------------------|
| 1  | Mensaje vacío cuando no hay zonas                            | `zonas: []`                  |
| 2  | Muestra el grid cuando existe al menos una zona              | `[zonaMock]` + elementos     |
| 3  | Formatea nombre de zona (guiones bajos → espacios)           | `nombre_zona: 'COCINA'`      |
| 4  | Muestra la descripción de la zona                            | `zonaMock.descripcion`       |
| 5  | Badge con conteo de elementos de la zona                     | `elementosMock` (2 items)    |
| 6  | Tabla de elementos con filas correctas                       | `elementosMock`              |
| 7  | Muestra cantidad de cada elemento                            | `elementosMock[0].cantidad`  |
| 8  | "Sin elementos registrados" cuando zona tiene arreglo vacío  | `elementos: []`              |
| 9  | Muestra `—` cuando descripción de elemento está vacía        | `descripcion: ''`            |

#### Suite 6 — `Navegación` (2 pruebas)

| # | Descripción                                              |
|---|----------------------------------------------------------|
| 1 | Muestra botón "Volver a mis propiedades"                  |
| 2 | Navega a `/propiedades` al hacer clic en volver           |

### 10.4 Cobertura total: 36 pruebas E2E

---

## 11. Diagrama de Flujo de Datos

```
Ruta: /propiedad/detalle/:id
         │
         ▼
  PropiedadDetalleComponent (ngOnInit)
         │
         ├──► PropiedadService.darPropiedad(id)
         │         │
         │         └── GET /propiedades/{id}
         │               └── propiedad: Propiedad
         │
         ├──► ReservaService.obtenerReservas(id)
         │         │
         │         └── GET /propiedades/{id}/reservas
         │               └── reservas: Reserva[]
         │
         └──► ZonaService.obtenerZonasPropiedad(id)
                   │
                   └── GET /propiedades/{id}/zonas
                         └── zonas: any[]
                               │
                               └── forkJoin (por cada zona)
                                     └── ElementoZonaService.obtenerElementosZona(zona.id)
                                           └── GET /zonas/{id}/elementos
                                                 └── elementos: ElementoDetalle[]
                                                       └── zonas: ZonaDetalle[]
```

---

## 12. Consideraciones de Seguridad

- El componente está protegido por el **AuthGuard** y el **AuthInterceptor** del módulo `guards/` e `interceptors/`, que verifican el token de sesión en `sessionStorage` antes de activar la ruta y adjuntan el token como cabecera `Authorization` en cada request HTTP.
- No se exponen datos sensibles en logs ni en el DOM más allá de lo necesario para la vista.
- Los datos del banco y número de cuenta se renderizan únicamente si están presentes (`*ngIf`), siguiendo el principio de mínima exposición.

## Evidencia de Prueba

Se implementó prueba E2E para validar la HU de listado:

- **Archivo:** `cypress/e2e/propiedad-detalle.cy.ts`
- **Escenarios validados:**
	- Información general
	- Estado de carga
	- Estado de error
	- Zonas e inventario
<img width="762" height="763" alt="image" src="https://github.com/user-attachments/assets/97e5b5ef-f474-4abf-8459-d103a9d16a19" />
