<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nbk05b36b.css';
import '../../css/n/nv9qcacyl.css';
import '../../css/f/fgo_pksht.css';
import '../../css/p/ph3jxnbzf.css';
import '../../css/o/olhy5zbmo.css';
import '../../css/w/w-kfylbhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<defs><clipPath id="SVGSJkC5dXi"><path class="nbk05b36b"/></clipPath></defs><g clip-path="url(#SVGSJkC5dXi)" transform="scale(.9375)" class="nv9qcacyl"><path class="fgo_pksht"/><path class="ph3jxnbzf"/><path class="olhy5zbmo"/><path class="w-kfylbhz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:sd-4x3" /></template>
