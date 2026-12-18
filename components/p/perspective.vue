<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yr9xbnbbl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yr9xbnbbl"/><line x1="10.25" x2="9" y1="4.5" y2="19.5"/><line x1="13.75" x2="15" y1="4.5" y2="19.5"/><line x1="4.75" x2="19.25" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:perspective" /></template>
