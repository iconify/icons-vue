<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrj6p8qat.css';
import '../../css/e/ej-tizilo.css';
import '../../css/u/u07rm6b4o.css';
import '../../css/d/d79oyzb2x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ej-tizilo"/><path class="u07rm6b4o"/><circle class="d79oyzb2x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:person-walking-cane" /></template>
