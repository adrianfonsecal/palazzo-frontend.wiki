## 🎨 Components

### Data Table (`components/ui/data-table.jsx`)

Powered by TanStack React Table:

```jsx
import { useReactTable, getCoreRowModel, flexRender } from '@tanstack/react-table';

export function DataTable({ columns, data }) {
  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
    // Add more features: sorting, filtering, pagination
  });
  
  return (
    <table>
      <thead>
        {table.getHeaderGroups().map(headerGroup => (
          <tr key={headerGroup.id}>
            {headerGroup.headers.map(header => (
              <th key={header.id}>
                {flexRender(header.column.columnDef.header, header.getContext())}
              </th>
            ))}
          </tr>
        ))}
      </thead>
      <tbody>
        {table.getRowModel().rows.map(row => (
          <tr key={row.id}>
            {row.getVisibleCells().map(cell => (
              <td key={cell.id}>
                {flexRender(cell.column.columnDef.cell, cell.getContext())}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

### Column Definitions (`app/(admin)/guests/columns.jsx`)

```jsx
export const columns = [
  {
    id: 'select',
    header: ({ table }) => (
      <input
        type="checkbox"
        checked={table.getIsAllPageRowsSelected()}
        onChange={table.getToggleAllPageRowsSelectedHandler()}
      />
    ),
    cell: ({ row }) => (
      <input
        type="checkbox"
        checked={row.getIsSelected()}
        onChange={row.getToggleSelectedHandler()}
      />
    ),
  },
  {
    accessorKey: 'family_name',
    header: 'Familia',
  },
  {
    accessorKey: 'phone_number',
    header: 'Teléfono',
  },
  {
    accessorKey: 'status',
    header: 'Estado',
    cell: ({ row }) => (
      <span className={`badge ${getStatusColor(row.original.status)}`}>
        {row.original.status}
      </span>
    ),
  },
  {
    id: 'actions',
    cell: ({ row }) => (
      <button onClick={() => handleEdit(row.original)}>
        Editar
      </button>
    ),
  },
];
```

### Invitation Templates

**Classic Elegant** (`components/ui/ClassicElegant.jsx`):
```jsx
export default function ClassicElegant({ invitation }) {
  const { wedding, family_name, guests } = invitation;
  const theme = wedding.theme_config;
  
  return (
    <div className="max-w-4xl mx-auto p-8" 
         style={{ color: theme.primary_color }}>
      <h1 className="text-4xl font-serif text-center">
        {wedding.couple_names}
      </h1>
      <p className="text-center mt-4">
        {new Date(wedding.event_date).toLocaleDateString()}
      </p>
      
      <div className="mt-8">
        <h2>Estimados {family_name}</h2>
        <p>Nos complace invitarles a nuestra boda...</p>
      </div>
      
      {/* RSVP Form */}
      <form className="mt-8">
        {guests.map(guest => (
          <GuestRSVPInput key={guest.id} guest={guest} />
        ))}
        <button type="submit">Confirmar Asistencia</button>
      </form>
    </div>
  );
}
```

**Modern Minimal** (`components/ui/ModernMinimal.jsx`):
```jsx
export default function ModernMinimal({ invitation }) {
  // Similar structure with different styling
  return (
    <div className="min-h-screen bg-gray-50">
      {/* Modern, clean design */}
    </div>
  );
}
```
