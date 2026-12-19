<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zgib97-et.css';
import '../../css/v/vu_1a4bdy.css';
import '../../css/o/opumabb1g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zgib97-et"/><path class="vu_1a4bdy"/><path class="opumabb1g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ghost" /></template>
