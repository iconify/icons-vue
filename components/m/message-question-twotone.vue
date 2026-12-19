<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lzahrzbxa.css';
import '../../css/e/esfacik5x.css';
import '../../css/w/ww86cw0zg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lzahrzbxa"/><path class="esfacik5x"/><path class="ww86cw0zg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-question-twotone" /></template>
