<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/twby8mlgl.css';
import '../../css/h/hgi9a9biu.css';
import '../../css/h/hex-qkmfl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="twby8mlgl"/><path class="hgi9a9biu"/><path class="hex-qkmfl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:card-holder-add" /></template>
