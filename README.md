<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
        <meta name="color-scheme" content="dark">
        <title>Yvonne Margaret S. Chi — BSCS Student Portfolio</title>
        <meta name="description" content="Portfolio of Yvonne Margaret S. Chi, a second-year BS Computer Science student at CATSU. Browse her journey, skills, involvement, and projects.">
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link href="https://fonts.googleapis.com/css2?family=Saira+Stencil+One&family=Titillium+Web:ital,wght@0,600;0,700;1,900&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
        <style>
            :root {
                --ink: #0a0c09;
                --olive: #8a9a5b;
                --khaki: #d8c9a0;
                --paper: #f1ecdc;
                --dim: #b4b8a6;
                --red: #ff3b30;
                --amber: #ffc400;
                --green: #30d158;
                --gold: #d9b968;
                --st: 'Saira Stencil One','Impact',sans-serif;
                --di: 'Titillium Web','Arial Narrow',sans-serif;
                --ui: 'Inter',-apple-system,BlinkMacSystemFont,sans-serif;
                --nav: 62px;
                color-scheme: dark;
                box-sizing: border-box;
                padding-top: env(safe-area-inset-top,0px);
                padding-bottom: env(safe-area-inset-bottom,0px)
            }

            *,*::before,*::after {
                box-sizing: inherit
            }

            html {
                scroll-behavior: smooth;
                scroll-padding-top: calc(var(--nav) + env(safe-area-inset-top,0px) + 28px)
            }

            body {
                margin: 0;
                background: var(--ink);
                color: var(--paper);
                font: 400 16px/1.6 var(--ui);
                -webkit-font-smoothing: antialiased;
                overflow-x: hidden
            }

            a {
                color: inherit
            }

            img {
                max-width: 100%;
                display: block
            }

            ::selection {
                background: var(--red);
                color: #fff
            }

            :focus-visible {
                outline: 2px solid var(--amber);
                outline-offset: 3px;
                border-radius: 6px
            }

            .skip {
                position: fixed;
                left: 12px;
                top: -60px;
                z-index: 100;
                background: var(--paper);
                color: var(--ink);
                font-weight: 700;
                padding: 10px 16px;
                border-radius: 8px;
                text-decoration: none;
                transition: top .15s
            }

            .skip:focus {
                top: 12px
            }

            /* Background: depth for the glass to refract */
            .bg {
                position: fixed;
                inset: 0;
                z-index: -1;
                overflow: hidden;
                background: radial-gradient(120% 80% at 50% 0,#17200f,var(--ink) 62%)
            }

            .bg i {
                position: absolute;
                border-radius: 50%;
                filter: blur(72px);
                opacity: .55;
                animation: float 24s ease-in-out infinite alternate
            }

            .o1 {
                width: 46vw;
                height: 46vw;
                left: -12vw;
                top: -10vw;
                background: #5d6e34
            }

            .o2 {
                width: 38vw;
                height: 38vw;
                right: -10vw;
                top: 24vh;
                background: #a5121f;
                animation-delay: -8s
            }

            .o3 {
                width: 42vw;
                height: 42vw;
                left: 26vw;
                bottom: -24vw;
                background: #b8860b;
                opacity: .34;
                animation-delay: -15s
            }

            @keyframes float {
                to {
                    transform: translate3d(4vw,3vh,0) scale(1.1)
                }
            }

            .topo {
                position: absolute;
                inset: -20%;
                background: repeating-radial-gradient(circle at 18% 28%,transparent 0 26px,rgba(216,201,160,.075) 26px 27px),repeating-radial-gradient(circle at 82% 70%,transparent 0 34px,rgba(216,201,160,.06) 34px 35px);
                transform: translateY(calc(var(--sy,0)*-.05px))
            }

            .mark {
                position: absolute;
                right: -3vw;
                top: 12vh;
                font: italic 900 40vw/1 var(--di);
                color: rgba(255,255,255,.025);
                -webkit-text-stroke: 1px rgba(216,201,160,.09);
                transform: translateY(calc(var(--sy,0)*-.12px))
            }

            .bar {
                position: fixed;
                top: 0;
                left: 0;
                right: 0;
                height: 3px;
                z-index: 60;
                transform-origin: 0 50%;
                transform: scaleX(0);
                background: linear-gradient(90deg,var(--olive),var(--amber),var(--red))
            }

            /* Crystal glass */
            .glass {
                position: relative;
                border-radius: 26px;
                background: linear-gradient(140deg,rgba(255,255,255,.11),rgba(255,255,255,.025) 42%,rgba(255,255,255,.06));
                -webkit-backdrop-filter: blur(14px) saturate(170%) brightness(1.1);
                backdrop-filter: blur(14px) saturate(170%) brightness(1.1);
                box-shadow: 0 34px 60px -28px rgba(0,0,0,.75),inset 0 1px 0 rgba(255,255,255,.4),inset 0 -1px 0 rgba(255,255,255,.07),inset 0 0 36px rgba(255,255,255,.035);
                transition: transform .35s cubic-bezier(.2,.8,.2,1),box-shadow .35s
            }

            .glass::before {
                content: "";
                position: absolute;
                inset: 0;
                border-radius: inherit;
                padding: 1px;
                pointer-events: none;
                background: linear-gradient(145deg,rgba(255,255,255,.6),rgba(255,255,255,.08) 28%,rgba(255,255,255,.03) 62%,rgba(255,255,255,.34));
                -webkit-mask: linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
                -webkit-mask-composite: xor;
                mask: linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
                mask-composite: exclude
            }

            .glass::after {
                content: "";
                position: absolute;
                inset: 0;
                border-radius: inherit;
                pointer-events: none;
                background: radial-gradient(420px circle at var(--mx,30%) var(--my,0%),rgba(255,255,255,.14),transparent 55%);
                opacity: 0;
                transition: opacity .3s
            }

            .glass:hover::after {
                opacity: 1
            }

            .mini {
                border-radius: 18px;
                background: linear-gradient(140deg,rgba(255,255,255,.085),rgba(255,255,255,.02));
                border: 1px solid rgba(255,255,255,.14);
                box-shadow: inset 0 1px 0 rgba(255,255,255,.22);
                -webkit-backdrop-filter: blur(8px);
                backdrop-filter: blur(8px);
                transition: transform .3s,border-color .3s
            }

            .mini:hover {
                transform: translateY(-3px);
                border-color: rgba(255,196,0,.45)
            }

            /* Reveal */
            .js .rv {
                opacity: 0;
                transform: translateY(26px);
                filter: blur(6px);
                transition: opacity .9s,transform .9s,filter .9s;
                transition-delay: var(--d,0s)
            }

            .js .rv.in {
                opacity: 1;
                transform: none;
                filter: none
            }

            .js .rv.done {
                transition: transform .35s cubic-bezier(.2,.8,.2,1),box-shadow .35s,border-color .3s;
                transition-delay: 0s
            }

            /* Nav */
            .nav {
                position: fixed;
                z-index: 30;
                top: calc(env(safe-area-inset-top,0px) + 12px);
                left: 50%;
                transform: translateX(-50%);
                width: min(1000px,calc(100% - 24px));
                height: var(--nav);
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 12px;
                padding: 0 12px 0 20px;
                border-radius: 999px
            }

            .brand {
                display: flex;
                align-items: center;
                gap: 10px;
                font: 900 italic 19px var(--di);
                text-decoration: none;
                white-space: nowrap
            }

            .brand s {
                width: 22px;
                height: 30px;
                border-radius: 7px 7px 11px 11px;
                background: linear-gradient(160deg,#e8e4d2,#8f9482);
                position: relative;
                text-decoration: none;
                box-shadow: 0 0 0 1px rgba(255,255,255,.4)
            }

            .brand s::after {
                content: "";
                position: absolute;
                top: 4px;
                left: 50%;
                width: 6px;
                height: 6px;
                margin-left: -3px;
                border-radius: 50%;
                background: var(--ink)
            }

            .menu {
                list-style: none;
                display: flex;
                gap: 2px;
                margin: 0;
                padding: 0
            }

            .menu a {
                display: block;
                padding: 9px 12px;
                border-radius: 999px;
                text-decoration: none;
                font-weight: 600;
                font-size: 13px;
                color: var(--dim);
                transition: background .2s,color .2s;
                white-space: nowrap
            }

            .menu a:hover {
                background: rgba(255,255,255,.09);
                color: var(--paper)
            }

            .menu a[aria-current="page"] {
                background: rgba(255,59,48,.5);
                color: #fff
            }

            .tg {
                display: none;
                width: 40px;
                height: 40px;
                border-radius: 50%;
                border: 1px solid rgba(255,255,255,.2);
                background: rgba(255,255,255,.07);
                color: var(--paper);
                font-size: 18px;
                cursor: pointer
            }

            @media(max-width: 1020px) {
                .tg {
                    display:block
                }

                .menu {
                    position: absolute;
                    top: calc(100% + 8px);
                    left: 0;
                    right: 0;
                    flex-direction: column;
                    padding: 10px;
                    border-radius: 24px;
                    background: rgba(14,18,10,.82);
                    -webkit-backdrop-filter: blur(20px);
                    backdrop-filter: blur(20px);
                    border: 1px solid rgba(255,255,255,.18);
                    display: none
                }

                .menu.open {
                    display: flex
                }

                .menu a {
                    padding: 12px 14px;
                    border-radius: 12px
                }
            }

            /* Live timing: sidebar on wide screens, wrapping bar on smaller ones */
            .tele {
                position: fixed;
                z-index: 25;
                color: var(--paper);
                display: flex;
                flex-wrap: wrap;
                align-items: center;
                justify-content: space-between;
                gap: 8px 16px;
                left: 12px;
                right: 12px;
                bottom: calc(12px + env(safe-area-inset-bottom,0px));
                padding: 10px 16px;
                border-radius: 18px
            }

            .tele .drv {
                display: none
            }

            .th {
                display: flex;
                align-items: center;
                gap: 8px;
                font-size: 11px;
                font-weight: 700;
                letter-spacing: .12em;
                color: var(--dim)
            }

            .th i {
                width: 7px;
                height: 7px;
                border-radius: 50%;
                background: var(--red);
                box-shadow: 0 0 8px var(--red);
                animation: blink 1.6s ease-in-out infinite
            }

            @keyframes blink {
                50% {
                    opacity: .45
                }
            }

            .tr {
                display: flex;
                align-items: center;
                gap: 10px;
                font-size: 12.5px
            }

            .tr em {
                font-style: normal;
                color: var(--dim);
                letter-spacing: .06em;
                text-transform: uppercase;
                font-size: 10px;
                font-weight: 600
            }

            .tr b {
                font-weight: 600;
                font-variant-numeric: tabular-nums
            }

            .chip {
                display: flex;
                align-items: center;
                gap: 6px
            }

            .td {
                width: 12px;
                height: 12px;
                border-radius: 50%;
                border: 2px solid rgba(255,255,255,.55);
                flex: none
            }

            .td.soft {
                background: var(--red)
            }

            .td.medium {
                background: var(--amber)
            }

            .td.hard {
                background: #fff
            }

            @media(min-width: 1440px) {
                .tele {
                    left:auto;
                    right: 28px;
                    bottom: auto;
                    top: 50%;
                    transform: translateY(-50%);
                    width: 200px;
                    flex-direction: column;
                    align-items: stretch;
                    padding: 20px;
                    border-radius: 22px;
                    gap: 14px
                }

                .tele .drv {
                    display: flex;
                    align-items: baseline;
                    gap: 8px
                }

                .tr {
                    justify-content: space-between
                }
            }

            .drv .n {
                font: italic 900 24px var(--di);
                color: var(--amber)
            }

            .drv .t {
                font-weight: 700;
                font-size: 13px
            }

            /* Hero */
            .wrap {
                max-width: 960px;
                margin: 0 auto;
                padding: 0 24px
            }

            .hero {
                min-height: 100svh;
                display: grid;
                align-items: center;
                gap: 44px;
                max-width: 960px;
                margin: 0 auto;
                padding: calc(var(--nav) + 70px) 24px 70px
            }

            @media(min-width: 900px) {
                .hero {
                    grid-template-columns:1.3fr .7fr
                }
            }

            .lights {
                display: flex;
                gap: 13px;
                margin-bottom: 30px
            }

            .lights span {
                width: 16px;
                height: 16px;
                border-radius: 50%;
                background: rgba(255,255,255,.08);
                border: 1px solid rgba(255,255,255,.18);
                animation: lu 2.6s ease-in-out 1 both
            }

            .lights span:nth-child(2) {
                animation-delay: .3s
            }

            .lights span:nth-child(3) {
                animation-delay: .6s
            }

            .lights span:nth-child(4) {
                animation-delay: .9s
            }

            .lights span:nth-child(5) {
                animation-delay: 1.2s
            }

            @keyframes lu {
                0% {
                    background: rgba(255,255,255,.08)
                }

                8%,70% {
                    background: var(--red);
                    box-shadow: 0 0 16px rgba(255,59,48,.85)
                }

                85%,100% {
                    background: var(--green);
                    box-shadow: 0 0 12px rgba(48,209,88,.65)
                }
            }

            .eyebrow {
                display: inline-block;
                font: 700 11.5px var(--di);
                letter-spacing: .2em;
                padding: 6px 14px;
                margin: 0 0 20px;
                border-radius: 999px;
                color: var(--khaki);
                background: rgba(255,255,255,.06);
                border: 1px solid rgba(255,255,255,.18)
            }

            h1.name {
                font: 400 clamp(2.5rem,7vw,4.9rem)/1 var(--st);
                letter-spacing: .01em;
                margin: 0 0 14px;
                text-transform: uppercase;
                background: linear-gradient(100deg,#fff 20%,var(--khaki) 50%,#fff 80%);
                background-size: 240% 100%;
                -webkit-background-clip: text;
                background-clip: text;
                color: transparent;
                animation: shine 7s ease-in-out infinite
            }

            @keyframes shine {
                50% {
                    background-position: 0 0
                }
            }

            .typed {
                font: 700 clamp(1.1rem,2.6vw,1.5rem) var(--di);
                color: var(--amber);
                min-height: 1.7em;
                margin: 0 0 16px;
                letter-spacing: .04em
            }

            .typed::after {
                content: "";
                display: inline-block;
                width: 2px;
                height: 1em;
                margin-left: 4px;
                vertical-align: -.12em;
                background: var(--amber);
                animation: blink 1s steps(1) infinite
            }

            .tagline {
                font-size: clamp(1.02rem,2vw,1.2rem);
                color: var(--dim);
                max-width: 50ch;
                margin: 0 0 28px
            }

            .cta {
                display: flex;
                gap: 14px;
                flex-wrap: wrap
            }

            .btn {
                display: inline-flex;
                align-items: center;
                gap: 8px;
                padding: 14px 26px;
                font: 600 15px var(--ui);
                border-radius: 999px;
                text-decoration: none;
                cursor: pointer;
                color: var(--paper);
                border: 1px solid rgba(255,255,255,.3);
                background: rgba(255,255,255,.07);
                -webkit-backdrop-filter: blur(12px);
                backdrop-filter: blur(12px);
                box-shadow: inset 0 1px 0 rgba(255,255,255,.3);
                transition: transform .2s,background .2s,box-shadow .2s
            }

            .btn:hover {
                transform: translateY(-2px);
                background: rgba(255,255,255,.14)
            }

            .btn:active {
                transform: scale(.97)
            }

            .btn.p {
                background: rgba(255,59,48,.55);
                box-shadow: 0 10px 28px rgba(255,59,48,.3),inset 0 1px 0 rgba(255,255,255,.35)
            }

            .btn.p:hover {
                background: rgba(255,59,48,.75)
            }

            .coord {
                margin: 26px 0 0;
                font: 600 11px var(--di);
                letter-spacing: .22em;
                color: var(--olive)
            }

            /* Dog tag */
            .dog {
                padding: 30px 26px 26px;
                max-width: 320px;
                justify-self: center;
                width: 100%
            }

            .dog .hole {
                width: 46px;
                height: 9px;
                border-radius: 9px;
                margin: -14px auto 20px;
                background: rgba(0,0,0,.55);
                box-shadow: inset 0 2px 3px rgba(0,0,0,.7),0 1px 0 rgba(255,255,255,.3)
            }

            .dog h3 {
                font: 400 1.45rem/1.15 var(--st);
                letter-spacing: .04em;
                margin: 0 0 14px;
                text-transform: uppercase
            }

            .dog dl {
                margin: 0;
                display: grid;
                gap: 9px
            }

            .dog dt {
                font: 700 9.5px var(--di);
                letter-spacing: .2em;
                color: var(--olive);
                text-transform: uppercase
            }

            .dog dd {
                margin: 0;
                font-weight: 600;
                font-size: 14px
            }

            .wave {
                display: flex;
                align-items: flex-end;
                gap: 3px;
                height: 26px;
                margin-top: 20px
            }

            .wave i {
                flex: 1;
                border-radius: 2px;
                background: linear-gradient(var(--amber),var(--red));
                animation: wv 1.4s ease-in-out infinite;
                animation-delay: calc(var(--k)*.09s);
                height: 30%
            }

            @keyframes wv {
                50% {
                    height: 100%
                }
            }

            /* Stats */
            .stats {
                max-width: 960px;
                margin: 0 auto 40px;
                padding: 0 24px;
                display: grid;
                grid-template-columns: repeat(4,1fr);
                gap: 14px
            }

            @media(max-width: 640px) {
                .stats {
                    grid-template-columns:repeat(2,1fr)
                }
            }

            .stat {
                padding: 18px 12px;
                text-align: center;
                border-radius: 20px
            }

            .stat b {
                display: block;
                font: italic 900 2.4rem/1.1 var(--di);
                color: var(--amber)
            }

            .stat span {
                font: 700 10.5px var(--di);
                letter-spacing: .16em;
                text-transform: uppercase;
                color: var(--dim)
            }

            /* Sections */
            .stops {
                display: flex;
                flex-direction: column;
                gap: 28px;
                padding-bottom: 30px
            }

            .sec {
                padding: 8px 0
            }

            .card {
                padding: 38px 36px 42px
            }

            @media(max-width: 640px) {
                .card {
                    padding:28px 22px 32px;
                    border-radius: 22px
                }
            }

            .tag {
                display: flex;
                align-items: center;
                flex-wrap: wrap;
                gap: 10px;
                margin-bottom: 16px;
                font: 700 11px var(--di);
                letter-spacing: .2em;
                color: var(--olive)
            }

            .board-label {
                font: 700 11.5px var(--di);
                letter-spacing: .14em;
                text-transform: uppercase;
                padding: 4px 12px;
                border-radius: 999px;
                background: var(--amber);
                color: #14110a
            }

            h2 {
                font: 400 clamp(1.7rem,4.2vw,2.4rem)/1.1 var(--st);
                letter-spacing: .03em;
                text-transform: uppercase;
                margin: 0 0 16px
            }

            .sec p {
                color: var(--dim);
                margin: 0 0 14px;
                max-width: 62ch
            }

            .about {
                display: flex;
                gap: 28px;
                align-items: flex-start
            }

            @media(max-width: 640px) {
                .about {
                    flex-direction:column;
                    align-items: center;
                    text-align: center
                }
            }

            .photo {
                flex: none;
                width: 124px;
                height: 124px;
                border-radius: 50%;
                overflow: hidden;
                position: relative;
                display: grid;
                place-items: center;
                border: 1px solid rgba(255,255,255,.35);
                box-shadow: 0 0 0 6px rgba(255,255,255,.05),0 16px 34px rgba(0,0,0,.5);
                background: linear-gradient(140deg,#3a4426,#14180d)
            }

            .photo b {
                font: italic 900 2.5rem var(--di);
                color: var(--amber)
            }

            .photo img {
                position: absolute;
                inset: 0;
                width: 100%;
                height: 100%;
                object-fit: cover
            }

            .chips {
                display: flex;
                gap: 8px;
                flex-wrap: wrap;
                margin-top: 16px
            }

            .chips span {
                font: 600 12.5px var(--ui);
                padding: 6px 14px;
                border-radius: 999px;
                color: var(--dim);
                background: rgba(255,255,255,.07);
                border: 1px solid rgba(255,255,255,.16);
                transition: background .2s,color .2s,transform .2s
            }

            .chips span:hover {
                background: var(--amber);
                color: #14110a;
                transform: translateY(-2px)
            }

            /* Campaign route */
            .route {
                --p: 0;
                position: relative;
                list-style: none;
                margin: 26px 0 0;
                padding: 0 0 0 36px
            }

            .route::before {
                content: "";
                position: absolute;
                left: 11px;
                top: 10px;
                bottom: 10px;
                width: 2px;
                border-radius: 2px;
                background: linear-gradient(var(--red),var(--amber) 55%,var(--olive));
                transform-origin: top;
                transform: scaleY(var(--p));
                box-shadow: 0 0 12px rgba(255,59,48,.5)
            }

            .route::after {
                content: "";
                position: absolute;
                left: 11px;
                top: 10px;
                bottom: 10px;
                width: 2px;
                background: rgba(255,255,255,.1);
                z-index: -1
            }

            .wp {
                position: relative;
                margin: 0 0 14px;
                padding: 18px 20px;
                display: grid;
                grid-template-columns: 1fr auto;
                gap: 12px
            }

            .wp::before {
                content: "";
                position: absolute;
                left: -32px;
                top: 24px;
                width: 14px;
                height: 14px;
                border-radius: 50%;
                background: var(--ink);
                border: 2px solid var(--amber);
                box-shadow: 0 0 10px rgba(255,196,0,.6)
            }

            .wp h3 {
                margin: 0;
                font-size: 16.5px;
                font-weight: 600
            }

            .wp .o {
                margin: 2px 0 6px;
                color: var(--khaki);
                font-size: 14px
            }

            .wp p {
                font-size: 14px;
                margin: 0
            }

            .yr {
                font: 700 12.5px var(--di);
                letter-spacing: .06em;
                color: var(--gold);
                white-space: nowrap
            }

            .info {
                display: grid;
                grid-template-columns: repeat(auto-fit,minmax(180px,1fr));
                gap: 12px;
                margin: 20px 0 0
            }

            .info div {
                padding: 14px 16px
            }

            .info dt {
                font: 700 10.5px var(--di);
                letter-spacing: .14em;
                text-transform: uppercase;
                color: var(--olive);
                margin: 0 0 6px
            }

            .info dd {
                margin: 0;
                font-weight: 600;
                font-size: 14.5px;
                line-height: 1.4
            }

            /* Quote */
            .quote {
                max-width: 620px;
                margin: 4px auto;
                text-align: center;
                padding: 28px 32px;
                border-radius: 24px
            }

            .quote p {
                font: italic 700 clamp(1.1rem,2.4vw,1.35rem)/1.4 var(--di);
                margin: 0 0 10px;
                color: var(--paper);
                max-width: none
            }

            .quote cite {
                font: 700 12.5px var(--di);
                letter-spacing: .14em;
                color: var(--amber);
                font-style: normal
            }

            .quote small {
                display: block;
                margin-top: 12px;
                font: 600 11px var(--di);
                letter-spacing: .3em;
                color: var(--olive)
            }

            /* Skills */
            .bars {
                display: grid;
                gap: 18px;
                margin: 26px 0 0;
                padding: 0;
                list-style: none;
                max-width: 560px
            }

            .bar-row {
                display: grid;
                grid-template-columns: 130px 1fr 34px;
                align-items: center;
                gap: 6px 14px;
                font-size: 14px
            }

            .bar-row .nm {
                font-weight: 600
            }

            .trk {
                height: 9px;
                border-radius: 5px;
                background: rgba(255,255,255,.1);
                overflow: hidden
            }

            .fl {
                display: block;
                height: 100%;
                width: 0;
                border-radius: 5px;
                background: linear-gradient(90deg,var(--red),var(--amber));
                box-shadow: 0 0 12px rgba(255,196,0,.4);
                transition: width 1.2s cubic-bezier(.2,.8,.2,1);
                position: relative;
                overflow: hidden
            }

            .fl::after {
                content: "";
                position: absolute;
                inset: 0;
                background: linear-gradient(100deg,transparent 30%,rgba(255,255,255,.55) 50%,transparent 70%);
                transform: translateX(-120%);
                animation: sweep 3.4s ease-in-out 1.4s infinite
            }

            @keyframes sweep {
                60%,100% {
                    transform: translateX(120%)
                }
            }

            .pc {
                font-weight: 700;
                font-size: 13px;
                color: var(--dim);
                text-align: right
            }

            .rk {
                grid-column: 2/4;
                margin-top: -4px;
                font: 700 9.5px var(--di);
                letter-spacing: .22em;
                text-transform: uppercase;
                color: var(--olive)
            }

            .note {
                margin-top: 18px;
                font: 600 12px var(--di);
                letter-spacing: .16em;
                color: var(--olive)
            }

            /* Roll call */
            .gh {
                font: 700 12px var(--di);
                letter-spacing: .2em;
                text-transform: uppercase;
                color: var(--amber);
                margin: 26px 0 10px
            }

            .roll {
                list-style: none;
                margin: 0;
                padding: 0;
                display: grid;
                gap: 10px
            }

            .roll li {
                display: grid;
                grid-template-columns: auto 1fr auto;
                align-items: center;
                gap: 14px;
                padding: 14px 18px
            }

            .rank {
                font-size: 11px;
                letter-spacing: -.1em;
                color: var(--amber);
                line-height: .8;
                text-align: center;
                width: 22px
            }

            .roll h4 {
                margin: 0;
                font-size: 15.5px;
                font-weight: 600
            }

            .roll .o {
                margin: 0;
                color: var(--khaki);
                font-size: 13.5px
            }

            /* Operations */
            .ops {
                list-style: none;
                margin: 22px 0 0;
                padding: 0;
                display: grid;
                gap: 12px
            }

            .op {
                display: grid;
                grid-template-columns: 38px 1fr auto;
                gap: 16px;
                align-items: start;
                padding: 20px 22px;
                border-left: 3px solid var(--red)
            }

            .pos {
                font: italic 900 20px var(--di);
                color: var(--amber)
            }

            .op h3 {
                margin: 0 0 6px;
                font-size: 16.5px;
                font-weight: 600
            }

            .op p {
                margin: 0;
                font-size: 14px
            }

            .stack {
                font: 700 11.5px var(--di)!important;
                letter-spacing: .08em;
                color: var(--amber)!important;
                margin-top: 8px!important
            }

            .lap {
                font: 700 12.5px var(--di);
                letter-spacing: .04em;
                color: var(--dim);
                white-space: nowrap
            }

            @media(max-width: 640px) {
                .op {
                    grid-template-columns:30px 1fr
                }

                .lap {
                    grid-column: 2
                }
            }

            /* Medals */
            .medals {
                list-style: none;
                margin: 24px 0 0;
                padding: 0;
                display: grid;
                grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
                gap: 14px
            }

            .medal {
                padding: 22px 20px;
                text-align: center
            }

            .rib {
                width: 26px;
                height: 34px;
                margin: 0 auto -12px;
                background: linear-gradient(90deg,var(--red) 0 33%,#fff 33% 66%,var(--red) 66%);
                clip-path: polygon(0 0,100% 0,100% 100%,50% 80%,0 100%)
            }

            .disc {
                position: relative;
                overflow: hidden;
                width: 66px;
                height: 66px;
                margin: 0 auto 14px;
                border-radius: 50%;
                display: grid;
                place-items: center;
                font: italic 900 26px var(--di);
                color: #3a2c00;
                background: radial-gradient(circle at 32% 28%,#fff6c9,#ffc400 46%,#a87400);
                box-shadow: inset 0 0 0 3px rgba(255,255,255,.35),0 12px 26px rgba(255,196,0,.3)
            }

            .medal.s .disc {
                background: radial-gradient(circle at 32% 28%,#fff,#c8cdc2 46%,#7b8274);
                color: #1d2218;
                box-shadow: inset 0 0 0 3px rgba(255,255,255,.4),0 12px 26px rgba(200,205,194,.22)
            }

            .disc::after {
                content: "";
                position: absolute;
                inset: -20%;
                background: linear-gradient(110deg,transparent 40%,rgba(255,255,255,.8) 50%,transparent 60%);
                transform: translateX(-130%)
            }

            .in .disc::after,.medal:hover .disc::after {
                animation: shine 1.5s .5s 1
            }

            .medal:hover .disc::after {
                animation-delay: 0s
            }

            @keyframes shine {
                to {
                    transform: translateX(130%)
                }
            }

            .medal h3 {
                margin: 0 0 8px;
                font-size: 15.5px;
                font-weight: 600
            }

            .medal p {
                margin: 0 auto 10px;
                font-size: 13.5px
            }

            .medal .yr {
                display: block
            }

            /* Orders + contact */
            .orders {
                display: grid;
                grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
                gap: 12px;
                margin: 22px 0 0
            }

            .orders div {
                padding: 18px
            }

            .orders dt {
                display: flex;
                align-items: center;
                gap: 8px;
                font: 700 11px var(--di);
                letter-spacing: .16em;
                text-transform: uppercase;
                color: var(--olive);
                margin: 0 0 8px
            }

            .orders dt::before {
                content: "";
                width: 12px;
                height: 12px;
                border-radius: 3px;
                border: 1.5px solid var(--amber)
            }

            .orders div:first-child dt::before {
                background: var(--amber);
                box-shadow: 0 0 10px var(--amber);
                animation: blink 1.8s infinite
            }

            .orders dd {
                margin: 0;
                font-weight: 600;
                font-size: 14.5px
            }

            .radio {
                margin-top: 22px;
                display: grid;
                gap: 10px;
                max-width: 420px
            }

            .radio a {
                display: flex;
                justify-content: space-between;
                padding: 15px 18px;
                text-decoration: none;
                font-weight: 600;
                font-size: 15px
            }

            .radio a span {
                color: var(--amber);
                transition: transform .2s
            }

            .radio a:hover span {
                transform: translateX(5px)
            }

            .morse {
                display: inline-flex;
                gap: 4px;
                margin-left: 4px;
                vertical-align: middle
            }

            .morse i {
                width: 6px;
                height: 6px;
                border-radius: 50%;
                background: var(--amber);
                animation: blink 1.2s infinite
            }

            .morse i:nth-child(2) {
                animation-delay: .2s;
                width: 16px;
                border-radius: 3px
            }

            .morse i:nth-child(3) {
                animation-delay: .4s
            }

            form {
                margin-top: 26px;
                display: grid;
                gap: 16px;
                max-width: 460px
            }

            .ff {
                display: flex;
                flex-direction: column;
                gap: 6px
            }

            .ff label {
                font-size: 13px;
                font-weight: 600;
                color: var(--dim)
            }

            .ff input,.ff textarea {
                font: 15px var(--ui);
                color: var(--paper);
                background: rgba(255,255,255,.06);
                border: 1px solid rgba(255,255,255,.18);
                border-radius: 12px;
                padding: 12px 14px;
                resize: vertical;
                transition: border-color .2s,box-shadow .2s
            }

            .ff input:focus,.ff textarea:focus {
                outline: none;
                border-color: var(--amber);
                box-shadow: 0 0 0 3px rgba(255,196,0,.18)
            }

            .fn {
                font-size: 12.5px;
                color: var(--dim);
                margin: 0!important
            }

            footer {
                max-width: 960px;
                margin: 0 auto;
                padding: 36px 24px 110px;
                color: var(--dim);
                font-size: 13px
            }

            footer p {
                margin: 0 0 6px
            }

            footer small {
                font: 700 11px var(--di);
                letter-spacing: .3em;
                color: var(--olive)
            }

            @media(prefers-reduced-motion:reduce) {
                html {
                    scroll-behavior: auto
                }

                *,*::before,*::after {
                    animation: none!important;
                    transition: none!important
                }

                .lights span {
                    background: var(--green)
                }

                .js .rv {
                    opacity: 1;
                    transform: none;
                    filter: none
                }

                .fl {
                    width: var(--w)
                }

                .route {
                    --p: 1
                }
            }
        </style>
    </head>
    <body>
        <script>
            document.documentElement.classList.add('js')
        </script>
        <a class="skip" href="#main">Skip to main content</a>
        <div class="bg" aria-hidden="true">
            <i class="o1"></i>
            <i class="o2"></i>
            <i class="o3"></i>
            <div class="topo"></div>
            <div class="mark">29</div>
        </div>
        <div class="bar" id="bar" aria-hidden="true"></div>
        <aside class="tele glass" aria-label="Decorative live timing widget">
            <div class="th">
                <i aria-hidden="true"></i>LIVE TIMING
            </div>
            <div class="drv">
                <span class="n">29</span>
                <span class="t">YVONNE MARGARET S. CHI</span>
            </div>
            <div class="tr">
                <em>Sector</em>
                <b id="tS">Formation Lap</b>
            </div>
            <div class="tr">
                <em>Tyre</em>
                <b class="chip">
                    <span class="td soft" id="tD" aria-hidden="true"></span>
                    <span id="tN">Soft</span>
                </b>
            </div>
            <div class="tr">
                <em>Session</em>
                <b id="tT">00:00</b>
            </div>
        </aside>
        <nav class="nav glass" aria-label="Primary">
            <a class="brand" href="#top">
                <s aria-hidden="true"></s>Y.M.S. Chi
            </a>
            <button class="tg" id="tg" type="button" aria-expanded="false" aria-controls="mn" aria-label="Toggle navigation menu">☰</button>
            <ul class="menu" id="mn">
                <li>
                    <a href="#about">About</a>
                </li>
                <li>
                    <a href="#journey">Journey</a>
                </li>
                <li>
                    <a href="#skills">Skills</a>
                </li>
                <li>
                    <a href="#involvement">Involvement</a>
                </li>
                <li>
                    <a href="#projects">Projects</a>
                </li>
                <li>
                    <a href="#achievements">Achievements</a>
                </li>
                <li>
                    <a href="#whats-next">Next</a>
                </li>
                <li>
                    <a href="#contact">Contact</a>
                </li>
            </ul>
        </nav>
        <header class="hero" id="top">
            <div>
                <div class="lights" aria-hidden="true">
                    <span></span>
                    <span></span>
                    <span></span>
                    <span></span>
                    <span></span>
                </div>
                <p class="eyebrow">PORTFOLIO — 2026 | 2027 SEASON</p>
                <h1 class="name">Yvonne Margaret S. Chi</h1>
                <p class="typed" id="typed" aria-label="Student leader, creative, and future data analyst">Student leader</p>
                <p class="tagline">Second-year BS Computer Science student at Catanduanes State University — learning to build, create, serve, and keep moving forward.</p>
                <div class="cta">
                    <a class="btn p" href="#projects">Explore my journey</a>
                    <a class="btn" href="#contact">Get in touch</a>
                </div>
                <p class="coord">CATANDUANES · 13.70°N 124.24°E</p>
            </div>
            <div class="dog glass tilt rv" style="--d:.2s">
                <div class="hole" aria-hidden="true"></div>
                <h3>
                    Chi,<br>Yvonne M.S.
                </h3>
                <dl>
                    <div>
                        <dt>Course</dt>
                        <dd>BS Computer Science · 2nd Year</dd>
                    </div>
                    <div>
                        <dt>Unit</dt>
                        <dd>CATSU · CICT</dd>
                    </div>
                    <div>
                        <dt>Duty</dt>
                        <dd>President, ORCS-SBNU</dd>
                    </div>
                    <div>
                        <dt>Car No.</dt>
                        <dd>29</dd>
                    </div>
                </dl>
                <div class="wave" aria-hidden="true">
                    <i style="--k:0"></i>
                    <i style="--k:1"></i>
                    <i style="--k:2"></i>
                    <i style="--k:3"></i>
                    <i style="--k:4"></i>
                    <i style="--k:5"></i>
                    <i style="--k:6"></i>
                    <i style="--k:7"></i>
                    <i style="--k:8"></i>
                    <i style="--k:9"></i>
                    <i style="--k:10"></i>
                    <i style="--k:11"></i>
                </div>
            </div>
        </header>
        <section class="stats" aria-label="Highlights">
            <div class="stat glass rv">
                <b data-count="3">0</b>
                <span>Awards</span>
            </div>
            <div class="stat glass rv" style="--d:.1s">
                <b data-count="2">0</b>
                <span>Organizations</span>
            </div>
            <div class="stat glass rv" style="--d:.2s">
                <b data-count="3">0</b>
                <span>Projects</span>
            </div>
            <div class="stat glass rv" style="--d:.3s">
                <b data-count="13">0</b>
                <span>Years learning</span>
            </div>
        </section>
        <main id="main">
            <div class="wrap">
                <div class="stops">
                    <section class="sec" id="about" aria-labelledby="h-about">
                        <div class="card glass tilt rv">
                            <div class="about">
                                <div class="photo">
                                    <b aria-hidden="true">YC</b>
                                    <img src="project.html.jpg" alt="Portrait of Yvonne Margaret S. Chi" onerror="this.remove()">
                                </div>
                                <div>
                                    <div class="tag">
                                        <span>BRIEFING //</span>
                                        <b class="board-label">Student profile</b>
                                    </div>
                                    <h2 id="h-about">About me</h2>
                                    <p>I’m Yvonne Margaret S. Chi, a second-year BS Computer Science student at Catanduanes State University.</p>
                                    <p>I enjoy art, music, photography, video editing, and poetry, while continuing to explore programming and technology. I’m also passionate about leadership, creativity, and learning through experience.</p>
                                    <p>I’m still discovering where my skills can take me, but I’m always willing to learn, create, and grow.</p>
                                    <div class="chips">
                                        <span>CS</span>
                                        <span>Art</span>
                                        <span>Music</span>
                                        <span>Photography</span>
                                        <span>Poetry</span>
                                        <span>F1</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </section>
                    <section class="sec" id="journey" aria-labelledby="h-journey">
                        <div class="card glass rv">
                            <div class="tag">
                                <span>CAMPAIGN MAP //</span>
                                <b class="board-label">Road to the grid</b>
                            </div>
                            <h2 id="h-journey">Academic journey</h2>
                            <p>Every driver has a career ladder — karting, then F4, F3, F2, before F1. Here’s mine.</p>
                            <ol class="route" id="route" style="list-style:none">
                                <li class="wp mini">
                                    <div>
                                        <h3>Elementary</h3>
                                        <p class="o">Cabugao Integrated School</p>
                                        <p>My early years introduced me to storytelling, singing, and Rondalla, where I discovered my love for creativity and music.</p>
                                    </div>
                                    <span class="yr">2013 — 2019</span>
                                </li>
                                <li class="wp mini">
                                    <div>
                                        <h3>Junior High School</h3>
                                        <p class="o">Cabugao Integrated School</p>
                                        <p>My scouting journey taught me discipline, teamwork, responsibility, and the value of growing through new experiences.</p>
                                    </div>
                                    <span class="yr">2019 — 2023</span>
                                </li>
                                <li class="wp mini">
                                    <div>
                                        <h3>Senior High School — ABM</h3>
                                        <p class="o">Cabugao Integrated School</p>
                                        <p>I found meaningful friendships, faced new challenges, and grew into a student leader through my two years of service as an SSLG Vice President.</p>
                                    </div>
                                    <span class="yr">2023 — 2025</span>
                                </li>
                                <li class="wp mini">
                                    <div>
                                        <h3>College — BS Computer Science</h3>
                                        <p class="o">Catanduanes State University (CATSU), CICT</p>
                                        <p>Now pursuing Computer Science at Catanduanes State University, I continue to learn, lead, create, and discover where my journey will take me.</p>
                                    </div>
                                    <span class="yr">2025 — Present</span>
                                </li>
                            </ol>
                            <dl class="info">
                                <div class="mini">
                                    <dt>Year level</dt>
                                    <dd>2nd Year</dd>
                                </div>
                                <div class="mini">
                                    <dt>Season</dt>
                                    <dd>A.Y. 2026 – 2027</dd>
                                </div>
                                <div class="mini">
                                    <dt>Status</dt>
                                    <dd>Kulang sa Tulog</dd>
                                </div>
                            </dl>
                        </div>
                    </section>
                    <aside class="quote glass rv">
                        <p>“Being second is to be the first of the ones who lose.”</p>
                        <cite>— Ayrton Senna</cite>
                        <small>STAND ALONE, TOGETHER</small>
                    </aside>
                    <section class="sec" id="skills" aria-labelledby="h-skills">
                        <div class="card glass rv">
                            <div class="tag">
                                <span>LOADOUT //</span>
                                <b class="board-label">Car setup</b>
                            </div>
                            <h2 id="h-skills">Under the Hood</h2>
                            <p>What’s under the hood — rated by how much time I’ve put in with each.</p>
                            <ul class="bars">
                                <li class="bar-row">
                                    <span class="nm">HTML5</span>
                                    <span class="trk">
                                        <span class="fl" data-pct="100"></span>
                                    </span>
                                    <span class="pc">100%</span>
                                </li>
                                <li class="bar-row">
                                    <span class="nm">CSS3</span>
                                    <span class="trk">
                                        <span class="fl" data-pct="100"></span>
                                    </span>
                                    <span class="pc">100%</span>
                                </li>
                                <li class="bar-row">
                                    <span class="nm">JavaScript</span>
                                    <span class="trk">
                                        <span class="fl" data-pct="100"></span>
                                    </span>
                                    <span class="pc">100%</span>
                                </li>
                                <li class="bar-row">
                                    <span class="nm">Accessibility</span>
                                    <span class="trk">
                                        <span class="fl" data-pct="100"></span>
                                    </span>
                                    <span class="pc">100%</span>
                                </li>
                                <li class="bar-row">
                                    <span class="nm">Project Organization</span>
                                    <span class="trk">
                                        <span class="fl" data-pct="100"></span>
                                    </span>
                                    <span class="pc">100%</span>
                                </li>
                            </ul>
                            <p class="note">RANK UP IN PROGRESS ▲</p>
                        </div>
                    </section>
                    <section class="sec" id="involvement" aria-labelledby="h-inv">
                        <div class="card glass rv">
                            <div class="tag">
                                <span>ROLL CALL //</span>
                                <b class="board-label">Off track</b>
                            </div>
                            <h2 id="h-inv">Involvement</h2>
                            <p>What I’m part of outside coursework, and the roles I’ve taken on along the way.</p>
                            <h3 class="gh">Organizations</h3>
                            <ul class="roll">
                                <li class="mini">
                                    <span class="rank" aria-hidden="true">★</span>
                                    <h4>ORGANIZED RESERVISTS OF CATANDUNAES STATE UNIVERSITY - School-Based National Service Reserve Corps Unit (ORCS-SBNU)</h4>
                                    <span class="yr">Present</span>
                                </li>
                            </ul>
                            <h3 class="gh">Leadership</h3>
                            <ul class="roll">
                                <li class="mini">
                                    <span class="rank" aria-hidden="true">
                                        ▲<br>▲
                                    </span>
                                    <div>
                                        <h4>President</h4>
                                        <p class="o">ORGANIZED RESERVISTS OF CATANDUANES STATE UNIVERSITY - School-Based National Service Reserve Corps Unit (ORCS-SBNU)</p>
                                    </div>
                                    <span class="yr">2026 — 2027</span>
                                </li>
                                </li>
                            </ul>
                        </div>
                    </section>
                    <section class="sec" id="projects" aria-labelledby="h-proj">
                        <div class="card glass rv">
                            <div class="tag">
                                <span>OPERATIONS //</span>
                                <b class="board-label">Race highlights</b>
                            </div>
                            <h2 id="h-proj">Projects</h2>
                            <ul class="ops">
                                <li class="op mini">
                                    <span class="pos" aria-hidden="true">P1</span>
                                    <div>
                                        <h3>Personal Portfolio Website</h3>
                                        <p>I’m building this portfolio website to bring together my journey as a Computer Science student, my creative interests, and the experiences that have shaped me. I’m designing and developing it myself while learning more about web development, responsive design, and interactive interfaces.</p>
                                        <p class="stack">HTML5 · CSS3 · JavaScript</p>
                                    </div>
                                    <span class="lap">2026 — In Progress</span>
                                </li>
                                <li class="op mini">
                                    <span class="pos" aria-hidden="true">P2</span>
                                    <div>
                                        <h3>Poetry &amp; Music</h3>
                                        <p>I use poetry and music as two of my favorite ways to express myself. I write poems that reflect my thoughts, experiences, and emotions, while music and covers allow me to explore performance and creativity in a different way.</p>
                                        <p class="stack">Poetry · Creative Writing · Singing · Music</p>
                                    </div>
                                    <span class="lap">Ongoing</span>
                                </li>
                                <li class="op mini">
                                    <span class="pos" aria-hidden="true">P3</span>
                                    <div>
                                        <h3>Leadership &amp; Organization Work</h3>
                                        <p>I’m continuing to grow as a student leader through my involvement in university organizations. I’m learning to contribute ideas, communicate with others, take responsibility, and turn plans into meaningful activities and experiences for the community.</p>
                                        <p class="stack">Leadership · Teamwork · Communication · Project Planning</p>
                                    </div>
                                    <span class="lap">2026 — Ongoing</span>
                                </li>
                            </ul>
                        </div>
                    </section>
                    <section class="sec" id="achievements" aria-labelledby="h-ach">
                        <div class="card glass rv">
                            <div class="tag">
                                <span>DECORATIONS //</span>
                                <b class="board-label">Podium finishes</b>
                            </div>
                            <h2 id="h-ach">Achievements</h2>
                            <p>Notable results and recognitions — this is where the trophies go.</p>
                            <ul class="medals">
                                <li class="medal mini">
                                    <div class="rib" aria-hidden="true"></div>
                                    <div class="disc" aria-hidden="true">★</div>
                                    <h3>Governor Joseph C. Cua — Outstanding Leadership Award</h3>
                                    <p>Recognition for outstanding leadership and service.</p>
                                    <span class="yr">2025</span>
                                </li>
                                <li class="medal mini">
                                    <div class="rib" aria-hidden="true"></div>
                                    <div class="disc" aria-hidden="true">1</div>
                                    <h3>Inang Catandungan — 1st Place</h3>
                                    <p>Singing competition that became one of my earliest memorable achievements.</p>
                                    <span class="yr">Grade 3</span>
                                </li>
                                <li class="medal s mini">
                                    <div class="rib" aria-hidden="true"></div>
                                    <div class="disc" aria-hidden="true">✦</div>
                                    <h3>SSLG Club Achievement Award</h3>
                                    <p>Recognition for my contributions and service as an SSLG Vice President.</p>
                                    <span class="yr">2023–2025</span>
                                </li>
                            </ul>
                        </div>
                    </section>
                    <section class="sec" id="whats-next" aria-labelledby="h-next">
                        <div class="card glass rv">
                            <div class="tag">
                                <span>ORDERS //</span>
                                <b class="board-label">Next on the calendar</b>
                            </div>
                            <h2 id="h-next">What’s next</h2>
                            <p>The next few laps on the plan.</p>
                            <dl class="orders">
                                <div class="mini">
                                    <dt>Soon</dt>
                                    <dd>Finishing projects and gaining experience.</dd>
                                </div>
                                <div class="mini">
                                    <dt>Learning now</dt>
                                    <dd>Growing my coding &amp; leadership.</dd>
                                </div>
                                <div class="mini">
                                    <dt>Long term</dt>
                                    <dd>Becoming a data analyst, hopefully.</dd>
                                </div>
                            </dl>
                        </div>
                    </section>
                    <section class="sec" id="contact" aria-labelledby="h-contact">
                        <div class="card glass rv">
                            <div class="tag">
                                <span>RADIO DISPATCH //</span>
                                <b class="board-label">Team radio</b>
                                <span class="morse" aria-hidden="true">
                                    <i></i>
                                    <i></i>
                                    <i></i>
                                </span>
                            </div>
                            <h2 id="h-contact">Get in touch</h2>
                            <p>Box box — let’s talk. Fastest way to reach me is email, or use the form below.</p>
                            <div class="radio">
                                <a class="mini" href="mailto:yvonne@example.com">
                                    Email <span aria-hidden="true">→</span>
                                </a>
                                <a class="mini" href="https://github.com/" target="_blank" rel="noopener noreferrer">
                                    GitHub <span aria-hidden="true">→</span>
                                </a>
                                <a class="mini" href="https://linkedin.com/" target="_blank" rel="noopener noreferrer">
                                    LinkedIn <span aria-hidden="true">→</span>
                                </a>
                            </div>
                            <form id="cf" novalidate>
                                <div class="ff">
                                    <label for="n">Name</label>
                                    <input id="n" type="text" autocomplete="name" required>
                                </div>
                                <div class="ff">
                                    <label for="e">Email</label>
                                    <input id="e" type="email" autocomplete="email" required>
                                </div>
                                <div class="ff">
                                    <label for="m">Message</label>
                                    <textarea id="m" rows="4" required></textarea>
                                </div>
                                <button class="btn p" type="submit" style="width:fit-content">Send message</button>
                                <p class="fn" id="fs" role="status"></p>
                            </form>
                        </div>
                    </section>
                </div>
            </div>
        </main>
        <footer>
            <p>© 2026 Yvonne Margaret S. Chi. Built for pit lane, not the paddock.</p>
            <small>STAND ALONE, TOGETHER</small>
        </footer>
        <script>
            (function() {
                "use strict";
                var $ = function(s, c) {
                    return (c || document).querySelector(s)
                }
                  , $$ = function(s, c) {
                    return [].slice.call((c || document).querySelectorAll(s))
                };
                var rm = matchMedia("(prefers-reduced-motion: reduce)").matches
                  , root = document.documentElement;

                /* Nav toggle */
                var tg = $("#tg")
                  , mn = $("#mn");
                tg.addEventListener("click", function() {
                    var o = mn.classList.toggle("open");
                    tg.setAttribute("aria-expanded", o)
                });
                $$("a", mn).forEach(function(a) {
                    a.addEventListener("click", function() {
                        mn.classList.remove("open");
                        tg.setAttribute("aria-expanded", "false")
                    })
                });

                /* Scroll: progress, parallax, active link, route draw, live timing */
                var secs = $$(".sec[id]")
                  , links = $$("a", mn)
                  , bar = $("#bar")
                  , route = $("#route")
                  , tS = $("#tS")
                  , tD = $("#tD")
                  , tN = $("#tN");
                var comps = [["soft", "Soft"], ["medium", "Medium"], ["soft", "Soft"], ["hard", "Hard"], ["medium", "Medium"]];
                function top(el) {
                    return el.getBoundingClientRect().top + scrollY
                }
                function onScroll() {
                    var y = scrollY
                      , max = root.scrollHeight - innerHeight;
                    bar.style.transform = "scaleX(" + (max > 0 ? y / max : 0) + ")";
                    root.style.setProperty("--sy", y);
                    var cur = null
                      , idx = -1
                      , ref = y + innerHeight * .4;
                    secs.forEach(function(s, i) {
                        var t = top(s);
                        if (t <= y + 170)
                            cur = s.id;
                        if (ref >= t - 40)
                            idx = i
                    });
                    links.forEach(function(a) {
                        a.getAttribute("href") === "#" + cur ? a.setAttribute("aria-current", "page") : a.removeAttribute("aria-current")
                    });
                    if (idx < 0) {
                        tS.textContent = "Formation Lap";
                        tD.className = "td soft";
                        tN.textContent = "Soft"
                    } else {
                        var l = $(".board-label", secs[idx]);
                        tS.textContent = l ? l.textContent : "Sector " + (idx + 1);
                        var c = comps[idx % comps.length];
                        tD.className = "td " + c[0];
                        tN.textContent = c[1]
                    }
                    if (route) {
                        var r = route.getBoundingClientRect();
                        route.style.setProperty("--p", Math.max(0, Math.min(1, (innerHeight * .65 - r.top) / r.height)))
                    }
                }
                addEventListener("scroll", function() {
                    requestAnimationFrame(onScroll)
                }, {
                    passive: true
                });
                onScroll();

                /* Reveal, count-up, skill bars */
                function count(el) {
                    var end = +el.dataset.count;
                    if (rm) {
                        el.textContent = end;
                        return
                    }
                    var t0 = performance.now();
                    (function f(t) {
                        var p = Math.min((t - t0) / 1200, 1);
                        el.textContent = Math.round(end * (1 - Math.pow(1 - p, 3)));
                        if (p < 1)
                            requestAnimationFrame(f)
                    }
                    )(t0)
                }
                function fill(el) {
                    $$(".fl", el).forEach(function(f) {
                        f.style.width = f.dataset.pct + "%"
                    })
                }
                $$(".fl").forEach(function(f) {
                    f.style.setProperty("--w", f.dataset.pct + "%")
                });
                function show(el) {
                    el.classList.add("in");
                    $$("[data-count]", el).forEach(count);
                    if (el.querySelector(".fl"))
                        fill(el);
                    setTimeout(function() {
                        el.classList.add("done")
                    }, 1300)
                }
                var items = $$(".rv");
                if ("IntersectionObserver" in window) {
                    var io = new IntersectionObserver(function(es) {
                        es.forEach(function(e) {
                            if (e.isIntersecting) {
                                show(e.target);
                                io.unobserve(e.target)
                            }
                        })
                    }
                    ,{
                        threshold: .12
                    });
                    items.forEach(function(el) {
                        io.observe(el)
                    })
                } else {
                    items.forEach(show)
                }

                /* Typed roles */
                var ty = $("#typed")
                  , roles = ["Student leader", "Creative storyteller", "BSCS student", "Future data analyst"]
                  , ri = 0
                  , ci = 0
                  , dl = false;
                if (rm) {
                    ty.textContent = roles.join(" · ")
                } else {
                    (function k() {
                        var w = roles[ri];
                        ci += dl ? -1 : 1;
                        ty.textContent = w.slice(0, ci);
                        var d = dl ? 32 : 72;
                        if (!dl && ci === w.length) {
                            dl = true;
                            d = 1400
                        } else if (dl && ci === 0) {
                            dl = false;
                            ri = (ri + 1) % roles.length;
                            d = 280
                        }
                        setTimeout(k, d)
                    }
                    )()
                }

                /* Glass: cursor-following light + gentle tilt */
                if (!rm && matchMedia("(hover: hover)").matches) {
                    $$(".glass").forEach(function(c) {
                        c.addEventListener("pointermove", function(e) {
                            var r = c.getBoundingClientRect()
                              , x = e.clientX - r.left
                              , y = e.clientY - r.top;
                            c.style.setProperty("--mx", x + "px");
                            c.style.setProperty("--my", y + "px");
                            if (c.classList.contains("tilt") && c.classList.contains("done"))
                                c.style.transform = "perspective(1000px) rotateX(" + ((y / r.height - .5) * -4) + "deg) rotateY(" + ((x / r.width - .5) * 5) + "deg)"
                        });
                        c.addEventListener("pointerleave", function() {
                            if (c.classList.contains("tilt"))
                                c.style.transform = ""
                        });
                    });
                }

                /* Session timer */
                var tT = $("#tT")
                  , t0 = Date.now();
                setInterval(function() {
                    var s = Math.floor((Date.now() - t0) / 1e3)
                      , m = Math.floor(s / 60);
                    tT.textContent = (m < 10 ? "0" : "") + m + ":" + (s % 60 < 10 ? "0" : "") + s % 60
                }, 1000);

                /* Contact form: validates, then opens the visitor's email app */
                var cf = $("#cf")
                  , fs = $("#fs");
                cf.addEventListener("submit", function(e) {
                    e.preventDefault();
                    var n = $("#n").value.trim()
                      , m = $("#e").value.trim()
                      , g = $("#m").value.trim();
                    if (!n || !/^\S+@\S+\.\S+$/.test(m) || !g) {
                        fs.textContent = "Please fill in your name, a valid email, and a message.";
                        return
                    }
                    fs.textContent = "Transmitting… opening your email app.";
                    location.href = "mailto:yvonne@example.com?subject=" + encodeURIComponent("Portfolio message from " + n) + "&body=" + encodeURIComponent(g + "\n\n— " + n + " (" + m + ")");
                });
            }
            )();
        </script>
    </body>
</html>
