<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dnblhqb8l.css';
import '../../css/b/b22rfdbej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dnblhqb8l"/><line x1="3.5" x2="20.5" y1="16.25" y2="16.25"/><circle class="b22rfdbej"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cake-slice" /></template>
