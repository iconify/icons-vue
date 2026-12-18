<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ngdmzgb0l.css';
import '../../css/n/nn2mznbaj.css';
import '../../css/r/rzpg6dbgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ngdmzgb0l"/><rect class="nn2mznbaj"/><path class="rzpg6dbgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clipboard-x" /></template>
