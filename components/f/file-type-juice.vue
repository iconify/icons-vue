<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<g transform="translate(.15 .15)scale(.98886)"><ellipse class="xhqtz654f"/><circle class="uewdi5bnn"/><g class="yxh5jgofy"><path class="e0-nw8bzf"/><path class="fg3lt6bzg"/><path class="hd3y97bra"/><path class="j71o7juku"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-juice" /></template>
<style>
.e0-nw8bzf {
  d: path("M15.59 29.24h1V2.93h-1z");
}

.fg3lt6bzg {
  d: path("M2.95 15.59v1h26.29v-1z");
}

.hd3y97bra {
  d: path("m7.16 6.44l-.72.7l18.59 18.6l.7-.7z");
}

.j71o7juku {
  d: path("m25.75 7.16l-.71-.71L6.43 25.02l.7.71z");
}

.uewdi5bnn {
  cx: 16.02px;
  cy: 16.02px;
  r: 13.52px;
  fill: none;
  stroke: var(--svg-color--ffc108, #ffc108);
  stroke-width: var(--svg-stroke-width--0-98px, 0.98px);
}

.xhqtz654f {
  cx: 16px;
  cy: 16.05px;
  fill: var(--svg-color--fce494, #fce494);
  rx: 13.16px;
  ry: 13.11px;
}

.yxh5jgofy {
  fill: var(--svg-color--ffc108, #ffc108);
}

</style>
