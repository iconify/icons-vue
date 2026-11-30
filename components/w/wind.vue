<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uuy827u2a.css';
import '../../css/x/x_4pkxj1i.css';
import '../../css/g/ggs00rbhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uuy827u2a"/><path class="x_4pkxj1i"/><path class="ggs00rbhg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wind" /></template>
