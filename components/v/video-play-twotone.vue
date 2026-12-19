<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v2cmpqgbf.css';
import '../../css/z/zbgqp5bho.css';
import '../../css/g/goncy8bat.css';
import '../../css/v/v-h7zy8td.css';
import '../../css/s/sy2f6chue.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v2cmpqgbf"/><path class="zbgqp5bho"/><path class="goncy8bat"/><path class="v-h7zy8td"/><path class="sy2f6chue"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video-play-twotone" /></template>
