<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sxlkndb9c.css';
import '../../css/s/spifz0bkb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sxlkndb9c"/><line x1="8" x2="8" y1="3.5" y2="20.5"/><line x1="3.5" x2="20.5" y1="12" y2="12"/><path class="spifz0bkb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bow-and-arrow" /></template>
