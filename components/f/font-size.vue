<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gaa_zlb8f.css';
import '../../css/x/xwzpbsg1c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gaa_zlb8f"/><line x1="8.5" x2="8.5" y1="4.5" y2="19.5"/><path class="xwzpbsg1c"/><line x1="17.5" x2="17.5" y1="10.5" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:font-size" /></template>
