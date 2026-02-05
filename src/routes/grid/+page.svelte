<script>
    import Grid from "gridjs-svelte";

    const data = [
        {
            id: 1,
            first_name: "Daryn",
            last_name: "Lente",
            email: "dlente0@va.gov",
        },
        {
            id: 2,
            first_name: "Kellsie",
            last_name: "Tetther",
            email: "ktetther1@vinaora.com",
        },
        {
            id: 3,
            first_name: "Derward",
            last_name: "Garms",
            email: "dgarms2@mtv.com",
        },
        {
            id: 4,
            first_name: "Elsey",
            last_name: "Steinson",
            email: "esteinson3@wired.com",
        },
        {
            id: 5,
            first_name: "Ezekiel",
            last_name: "Baggett",
            email: "ebaggett4@dagondesign.com",
        },
        {
            id: 6,
            first_name: "Mella",
            last_name: "Abry",
            email: "mabry5@live.com",
        },
        {
            id: 7,
            first_name: "Ray",
            last_name: "Sherebrooke",
            email: "rsherebrooke6@macromedia.com",
        },
        {
            id: 8,
            first_name: "Cobby",
            last_name: "Rieflin",
            email: "crieflin7@merriam-webster.com",
        },
        {
            id: 9,
            first_name: "Fina",
            last_name: "Icom",
            email: "ficom8@odnoklassniki.ru",
        },
        {
            id: 10,
            first_name: "Roselia",
            last_name: "Emanuele",
            email: "remanuele9@sciencedaily.com",
        },
    ];
</script>

<Grid search sort pagination={{enabled:true, limit:5}} {data} />

<style global>
    @import "https://cdn.jsdelivr.net/npm/gridjs/dist/theme/mermaid.min.css";
</style>
