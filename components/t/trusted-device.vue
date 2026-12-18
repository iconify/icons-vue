<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tyrrkob4j.css';
import '../../css/i/iqicbsbnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="tyrrkob4j"/><line x1="2.5" x2="21.5" y1="19" y2="19"/><path class="iqicbsbnd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trusted-device" /></template>
