<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/ogs7pblpc.css';
import '../../css/p/pw-kt6v8d.css';
import '../../css/b/bsmurc1su.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ogs7pblpc"/><path class="pw-kt6v8d"/><path class="bsmurc1su"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:repeat-one" /></template>
