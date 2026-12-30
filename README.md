# Modal Multiuso en Blazor

Componente de ventana modal reutilizable para Blazor, basado en el tutorial **«Una ventana modal, mil usos en Blazor»** (`https://youtu.be/3ja8QUyBlMQ`) de **@ProgramaTore**.

## Características

- **Contenido dinámico (`ChildContent`)**: acepta HTML, formularios o componentes Razor (por ejemplo, un campo de entrada, una alerta o el clásico componente Contador) adaptándose a lo que se inyecte.
- **Visibilidad bidireccional (`@bind-IsVisible`)**: combina el parámetro `IsVisible` (`bool`) con `IsVisibleChanged` (`EventCallback<bool>`).
- **Eventos de confirmación y cancelación**: expone `OnAccept` y `OnCancel` (`EventCallback`) bajo el patrón publicador-suscriptor para notificar al componente padre.

## Estructura sugerida

- `Shared/Modal.razor`: definición del componente modal.
- `Pages/Home.razor` (o componente padre): ejemplo de uso con `@bind-IsVisible`, `ChildContent` y manejadores de eventos.

## Ejemplo de uso en el componente padre

```razor
<button class="btn btn-primary" @onclick="AbrirModal">Ingresar nombre</button>

<Modal @bind-IsVisible="mostrarModal" OnAccept="ModalOnAccept" OnCancel="ModalOnCancel">
    <label class="form-label">Nombre</label>
    <input class="form-control" @bind="nombreIngresado" />
</Modal>

@if (!string.IsNullOrWhiteSpace(nombreGuardado))
{
    <p class="mt-3">Nombre guardado: <strong>@nombreGuardado</strong></p>
}

@code {
    private bool mostrarModal;
    private string nombreIngresado = string.Empty;
    private string nombreGuardado = string.Empty;

    private void AbrirModal()
    {
        mostrarModal = true;
    }

    private void ModalOnAccept()
    {
        nombreGuardado = nombreIngresado;
    }

    private void ModalOnCancel()
    {
        // No se impactan cambios en el padre
    }
}