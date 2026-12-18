<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xiv-o-bai.css';
import '../../css/f/fbtw6ubha.css';
import '../../css/f/furo9cekm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xiv-o-bai"/><path class="fbtw6ubha"/><path class="furo9cekm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:waves" /></template>
