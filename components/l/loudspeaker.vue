<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/eim9_71-m.css';
import '../../css/z/zzhc11baa.css';
import '../../css/e/eddrzt85p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="eim9_71-m"/><path class="zzhc11baa"/><line x1="4.75" x2="4.75" y1="13.5" y2="21"/><path class="eddrzt85p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:loudspeaker" /></template>
