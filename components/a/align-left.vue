<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ihnkkflcd.css';
import '../../css/c/c80vp_yzx.css';
import '../../css/v/vi_w7lm8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ihnkkflcd"/><path class="c80vp_yzx"/><path class="vi_w7lm8h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:align-left" /></template>
