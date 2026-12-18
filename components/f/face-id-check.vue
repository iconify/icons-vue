<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vlwvoq9lo.css';
import '../../css/o/od9q59bcy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vlwvoq9lo"/><line x1="9" x2="9" y1="8.5" y2="10"/><line x1="15" x2="15" y1="8.5" y2="10"/><path class="od9q59bcy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:face-id-check" /></template>
