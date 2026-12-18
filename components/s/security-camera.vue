<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/ln_fvllqs.css';
import '../../css/e/ehit5ybia.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ln_fvllqs"/><path class="ehit5ybia"/><line x1="20.5" x2="20.5" y1="12.5" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:security-camera" /></template>
