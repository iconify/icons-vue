<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sw3u77b9v.css';
import '../../css/c/c9wfd5j8z.css';
import '../../css/d/dxhadunkb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sw3u77b9v"/><path class="c9wfd5j8z"/><path class="dxhadunkb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:messages" /></template>
