# Modal Multiuso en Blazor

Componente de ventana modal reutilizable para Blazor, basado en el tutorial **«Una ventana modal, mil usos en Blazor»** (`https://youtu.be/3ja8QUyBlMQ`) de **@ProgramaTore**.

[![Una ventana modal, mil usos en Blazor](https://img.youtube.com/vi/3ja8QUyBlMQ/maxresdefault.jpg)](https://youtu.be/3ja8QUyBlMQ)

## Características

- **Contenido dinámico (`ChildContent`)**: acepta HTML, formularios o componentes Razor (por ejemplo, un campo de entrada, una alerta o el clásico componente Contador) adaptándose a lo que se inyecte.
- **Visibilidad bidireccional (`@bind-IsVisible`)**: combina el parámetro `IsVisible` (`bool`) con `IsVisibleChanged` (`EventCallback<bool>`).
- **Eventos de confirmación y cancelación**: expone `OnAccept` y `OnCancel` (`EventCallback`) bajo el patrón publicador-suscriptor para notificar al componente padre.

## Estructura sugerida

- `Shared/Modal.razor`: definición del componente modal.
- `Pages/Home.razor` (o componente padre): ejemplo de uso con `@bind-IsVisible`, `ChildContent` y manejadores de eventos.

## Ejemplo de uso en el componente padre

```razor
@page "/"

<button @onclick="AbrirModal">Ingresar nombre</button>

@if (!string.IsNullOrEmpty(nombreGuardado))
{
    <p>Hola, @nombreGuardado</p>
}

<Modal @bind-IsVisible="mostrarModal" 
    OnAccept="Modal_OnAccept" 
    OnCancel="Modal_OnCancel">

    <input type="text"
           @bind="nombreIngresado"
           @bind:event="oninput"
           placeholder="Escribí tu nombre..." />
</Modal>

@code {
    private bool mostrarModal = false;
    private string nombreIngresado = string.Empty;
    private string nombreGuardado = string.Empty;

    private void AbrirModal()
    {
        nombreIngresado = nombreGuardado;
        mostrarModal = true;
    }

    private void Modal_OnAccept()
    {
        //Ejemplo: Persistir en base de datos
        nombreGuardado = nombreIngresado;
    }

    private void Modal_OnCancel()
    {
        
    }
}
