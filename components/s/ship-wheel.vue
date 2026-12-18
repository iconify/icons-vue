<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v90gbqbox.css';
import '../../css/p/peiq2hfxm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="v90gbqbox"/><circle class="peiq2hfxm"/><line x1="13.75" x2="21" y1="12" y2="12"/><line x1="13.24" x2="18.36" y1="13.24" y2="18.36"/><line x1="12" x2="12" y1="13.75" y2="21"/><line x1="10.76" x2="5.64" y1="13.24" y2="18.36"/><line x1="10.25" x2="3" y1="12" y2="12"/><line x1="10.76" x2="5.64" y1="10.76" y2="5.64"/><line x1="12" x2="12" y1="10.25" y2="3"/><line x1="13.24" x2="18.36" y1="10.76" y2="5.64"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ship-wheel" /></template>
