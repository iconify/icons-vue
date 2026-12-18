<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/ar34e-b4p.css';
import '../../css/s/s5egqjbpr.css';
import '../../css/e/evk59hpdu.css';
import '../../css/h/h5bd2mbel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ar34e-b4p"/><rect class="s5egqjbpr"/><circle class="evk59hpdu"/><circle class="h5bd2mbel"/><line x1="8" x2="6" y1="18" y2="21"/><line x1="16" x2="18" y1="18" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:train" /></template>
