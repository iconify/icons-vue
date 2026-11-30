<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qqcxlolpp.css';
import '../../css/i/igkxq7b0r.css';
import '../../css/h/hw1rx4bff.css';
import '../../css/r/ronmg7b0l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qqcxlolpp"/><path class="igkxq7b0r"/><path class="hw1rx4bff"/><path class="ronmg7b0l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chevrons-left-duotone" /></template>
