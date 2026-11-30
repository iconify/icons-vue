<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/niu5xehyq.css';
import '../../css/t/touien8ff.css';
import '../../css/r/rw6ho_bav.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="niu5xehyq"/><path class="touien8ff"/><path class="niu5xehyq"/><path class="rw6ho_bav"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gem-duotone" /></template>
