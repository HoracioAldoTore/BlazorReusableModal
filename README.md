# BlazorReusableModal

Componente de ventana modal reutilizable y multiuso para Blazor, evolucionado a partir de [`BlazorModalWindow`](https://github.com/HoracioAldoTore/BlazorModalWindow) y acompañado por el video [**Una ventana modal, mil usos en Blazor**](https://youtu.be/3ja8QUyBlMQ) (**@ProgramaTore**).

[![Una ventana modal, mil usos en Blazor](https://img.youtube.com/vi/3ja8QUyBlMQ/maxresdefault.jpg)](https://youtu.be/3ja8QUyBlMQ)

## Por qué esta versión

- **Contenido desacoplado (`ChildContent`)**: inyecta inputs, alertas o componentes completos (como el contador) sin modificar el modal.
- **Estado bidireccional (`@bind-IsVisible`)**: sincroniza apertura y cierre entre padre e hijo mediante `IsVisible` e `IsVisibleChanged`.
- **Eventos explícitos (`OnAccept` / `OnCancel`)**: separa la confirmación (persistencia o actualización de estado) de la cancelación sin mutar datos del padre.
- **Edición segura**: en el ejemplo se copia el valor actual al abrir y solo se confirma en `Modal_OnAccept`.

## API del componente

| Miembro | Tipo | Propósito |
| :--- | :--- | :--- |
| `IsVisible` | `bool` | Controla si el modal se renderiza. |
| `IsVisibleChanged` | `EventCallback<bool>` | Habilita el enlace bidireccional `@bind-IsVisible`. |
| `ChildContent` | `RenderFragment?` | Contenido dinámico del cuerpo del modal. |
| `OnAccept` | `EventCallback` | Se dispara al confirmar la acción. |
| `OnCancel` | `EventCallback` | Se dispara al cancelar o cerrar sin guardar. |

## Estructura del proyecto

- `Shared/Modal.razor`: implementación del componente modal.
- `Pages/Home.razor`: ejemplo de integración con estado local y eventos.

## Ejemplo de uso

```razor
@page "/"

<button class="btn btn-primary" @onclick="AbrirModal">Ingresar nombre</button>

@if (!string.IsNullOrEmpty(nombreGuardado))
{
    <p class="mt-3">Hola, <strong>@nombreGuardado</strong></p>
}

<Modal @bind-IsVisible="mostrarModal" OnAccept="Modal_OnAccept" OnCancel="Modal_OnCancel">
    <input type="text"
           class="form-control"
           @bind="nombreIngresado"
           @bind:event="oninput"
           placeholder="Escribí tu nombre..." />
</Modal>

@code {
    private bool mostrarModal;
    private string nombreIngresado = string.Empty;
    private string nombreGuardado = string.Empty;

    private void AbrirModal()
    {
        nombreIngresado = nombreGuardado;
        mostrarModal = true;
    }

    private void Modal_OnAccept()
    {
        // Ejemplo: persistir en base de datos o API
        nombreGuardado = nombreIngresado;
    }

    private void Modal_OnCancel()
    {
        // Se descartan los cambios temporales sin tocar nombreGuardado
    }
}