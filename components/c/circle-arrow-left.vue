<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9tr6bcfx.css';
import '../../css/v/vsk0alb7r.css';
import '../../css/r/rz4dtwbab.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="vsk0alb7r"/><path transform="matrix(.5 0 0 .5 6 6)" class="rz4dtwbab"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:circle-arrow-left" /></template>
