<script lang="ts">
    import { VTC } from "#lib/timescale.ts";

    let useVTC = $state(true);

    // NOTE: i changed this to use the actual timezone instead of the Z
    // make sure to change it to your timezone (+13:00) when you make changes
    // imma figure out how to use ts github api thingy later
    const lastUpdated = Date.parse("2026-12-09T21:46:00+09:00"); // how do i use the github api????

    const formattedDate = new Intl.DateTimeFormat("en-US", {
        timeZone: "UTC",
        year: "numeric",
        month: "long",
        day: "numeric",
    }).format(lastUpdated);
</script>

<section>
    <footer>
        <p>
            Made by
            <a href="https://kekevids134.github.io">kekeee</a> and
            <a href="https://www.lapis-lanzuli.dev">la peace</a> with passion,
            and notably
            <strong><em><u>not a cl*nker</u></em></strong>.
        </p>

        <p class="last-updated">
            Last updated at
            <button
                onclick={() => {
                    useVTC = !useVTC;
                }}
            >
                <code>
                    {#if useVTC}
                        VTC {VTC.from(lastUpdated)}
                    {:else}
                        {formattedDate} UTC
                    {/if}
                </code>
            </button>
        </p>
    </footer>
</section>

<style>
    footer {
        text-align: center;
    }

    footer .last-updated {
        opacity: 0.75;
    }
</style>
