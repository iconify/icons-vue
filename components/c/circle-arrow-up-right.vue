<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9tr6bcfx.css';
import '../../css/s/seimx55im.css';
import '../../css/o/ob6zbf2fd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="seimx55im"/><path transform="matrix(.48 0 0 .48 6.24 6.24)" class="ob6zbf2fd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:circle-arrow-up-right" /></template>
