<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gdq-31bbj.css';
import '../../css/p/pb_gkvb_t.css';
import '../../css/y/y3igw-biu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gdq-31bbj"/><path class="pb_gkvb_t"/><path class="y3igw-biu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:colorfilter" /></template>
