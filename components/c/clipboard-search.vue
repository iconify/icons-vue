<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ngdmzgb0l.css';
import '../../css/n/nn2mznbaj.css';
import '../../css/m/mieitetne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ngdmzgb0l"/><rect class="nn2mznbaj"/><path class="mieitetne"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clipboard-search" /></template>
