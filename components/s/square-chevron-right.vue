<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9tr6bcfx.css';
import '../../css/p/p5d-0pbnv.css';
import '../../css/f/f_300tb0v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="p5d-0pbnv"/><path transform="matrix(.52 0 0 .52 5.76 5.76)" class="f_300tb0v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:square-chevron-right" /></template>
