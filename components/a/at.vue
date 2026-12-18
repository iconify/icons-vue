<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ip1obgbcd.css';
import '../../css/a/aqhok2bbj.css';
import '../../css/g/gfhak7blg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ip1obgbcd"/><circle class="aqhok2bbj"/><path class="gfhak7blg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:at" /></template>
