<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fpp5wsmaj.css';
import '../../css/s/sdki5i2pt.css';
import '../../css/q/qkllh3m2d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fpp5wsmaj"/><path class="sdki5i2pt"/><path class="qkllh3m2d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:code-twotone" /></template>
