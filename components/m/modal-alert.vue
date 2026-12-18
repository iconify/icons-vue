<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c7u65gb0j.css';
import '../../css/l/ldkzajbpm.css';
import '../../css/n/n5wl17-jm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c7u65gb0j"/><path class="ldkzajbpm"/><line x1="9" x2="15" y1="10" y2="10"/><path class="n5wl17-jm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:modal-alert" /></template>
