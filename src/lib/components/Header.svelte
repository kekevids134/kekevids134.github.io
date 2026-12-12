<header>
    <h1><b class="kekeee">kekeee</b>'s random shenanigans</h1>

    <nav id="internal">
        <a href="/">home</a>
        <a href="/about">about me</a>
    </nav>

    <nav id="external">
        <a
            href="https://www.youtube.com/@fixthestars"
            target="_blank"
            rel="noopener noreferrer"
        >
            youtube
        </a>
        <a href="https://senkavatisya.nekoweb.org/">
            pinakakamatayan webring (ish) (temp link)
        </a>
    </nav>
</header>

<!-- wip. ignore this shitty ahh design -->

<style>
    header h1 {
        color: var(--baba-light);
    }

    nav {
        font-size: 0.9em;
    }

    /* WYSI WYFSI */

    #internal {
        background-color: var(--baba-lightest);
        box-shadow: inset 0 0 1em var(--baba);
        display: flex;
        flex-direction: row;
        gap: 1em;
        align-items: center;
        justify-content: center;
    }

    #internal a {
        color: var(--baba);
    }

    #internal a:hover {
        color: var(--baba-light);
    }

    #external {
        background: linear-gradient(
            to bottom,
            var(--liwayway-light),
            var(--liwayway-lightest)
        );

        display: flex;
        flex-direction: row;
        gap: 1em;
        align-items: center;
        justify-content: center;
    }

    #external a {
        color: var(--liwayway);
    }

    #external a:hover {
        color: var(--liwayway-light);
    }

    .kekeee {
        transition: 2s ease;
        cursor: pointer;
        color: var(--baba);
    }

    .kekeee:hover {
        letter-spacing: 0.1em;
        transition: 200ms ease;
    }
</style>
