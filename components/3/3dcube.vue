<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m0kgu3iqp.css';
import '../../css/f/f-b11bs3n.css';
import '../../css/l/lrj14zynt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m0kgu3iqp"/><path class="f-b11bs3n"/><path class="lrj14zynt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:3dcube" /></template>
