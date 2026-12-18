<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uf1t2nivg.css';
import '../../css/h/hxfdokbbi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uf1t2nivg"/><line x1="5" x2="5" y1="16.75" y2="20.5"/><path class="hxfdokbbi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gateway" /></template>
