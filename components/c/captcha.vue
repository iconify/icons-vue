<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kzeg54b4h.css';
import '../../css/l/ltrlsebhh.css';
import '../../css/s/spzci0bty.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="kzeg54b4h"/><path class="ltrlsebhh"/><path class="spzci0bty"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:captcha" /></template>
