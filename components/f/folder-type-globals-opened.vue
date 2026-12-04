<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="dn8p_tytf"/><path class="ad-c1db2z"/><g class="v7cdu4lyy"><circle class="bu83fgxnp"/><ellipse class="f36usccnh"/><path class="deeo9x4fd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:folder-type-globals-opened" /></template>
<style>
.ad-c1db2z {
  fill: var(--svg-color--7bdbb1, #7bdbb1);
  d: path("M25.7 13.7H.5l3.8 12.8h25.2z");
}

.bu83fgxnp {
  cx: 22px;
  cy: 22px;
  r: 7px;
  fill: var(--svg-color--d4f5e5, #d4f5e5);
}

.deeo9x4fd {
  d: path("M15 22h14m-13-3.5h12m-12 7h12");
}

.dn8p_tytf {
  fill: var(--svg-color--7bdbb1, #7bdbb1);
  d: path("M27.5 5.5h-9.3l-2.1 4.2H4.4v16.8h25.2v-21Zm0 18.7H6.6V11.8h20.8Zm0-14.5h-8.2l1.1-2.1h7.1Z");
}

.f36usccnh {
  cx: 22px;
  cy: 22px;
  rx: 3px;
  ry: 7px;
}

.v7cdu4lyy {
  fill: none;
  stroke: var(--svg-color--0e4d31, #0e4d31);
}

</style>
