<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ixa1c3lmr.css';
import '../../css/j/jvx0gaclu.css';
import '../../css/l/l47upbcwx.css';
import '../../css/n/ndpg37_5i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ixa1c3lmr"/><path class="jvx0gaclu"/><path class="l47upbcwx"/><path class="ndpg37_5i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:paintbrush-filled" /></template>
