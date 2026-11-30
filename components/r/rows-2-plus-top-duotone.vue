<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/e/ej7qgq1ff.css';
import '../../css/u/u7vuhfbol.css';
import '../../css/p/pb3hv2bab.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ej7qgq1ff"/><path class="u7vuhfbol"/><path class="pb3hv2bab"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:rows-2-plus-top-duotone" /></template>
