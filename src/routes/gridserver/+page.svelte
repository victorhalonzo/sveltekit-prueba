<script>
    import Grid from "gridjs-svelte";

    const columns = [
        {
            name: "Nombre",
        },
        {
            name: "nick",
            sort: false,
        },
        {
            name: "email",
            sort: false,
        },
    ];

     const columns2 = [
        {
            name: "Título",
        },
        {
            name: "Director",
            sort: false,
        },
        {
            name: "Productor",
            sort: false,
        },
    ];
</script>
<h1>Usuarios</h1>
<Grid
    columns={columns}
    search
    sort
    pagination={{ enabled: true, limit: 5 }}
    server={{
        url: "https://jsonplaceholder.typicode.com/users",
        then: (data) =>
            data.map((user) => {
                return [user.name, user.username, user.email];
            }),
    }}
/>
<br />
<h1>Películas</h1>
<Grid
    columns={columns2}
    search
    sort
    pagination={{ enabled: true, limit: 5 }}
    server={{
        url: "https://swapi.dev/api/films/",
        then: (data) =>
            data.results.map((film) => {
                return [film.title, film.director, film.producer];
            }),
    }}
/>

<style global>
    @import "https://cdn.jsdelivr.net/npm/gridjs/dist/theme/mermaid.min.css";
</style>
