<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/ouo9gdc9e.css';
import '../../css/f/f20zuk91b.css';
import '../../css/n/nlfqqub6j.css';
import '../../css/c/cjchekbbr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ouo9gdc9e"/><path class="f20zuk91b"/><path class="nlfqqub6j"/><path class="cjchekbbr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-remove-bulk" /></template>
