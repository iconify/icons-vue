<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dly0etbxd.css';
import '../../css/p/ppd-ypb8q.css';
import '../../css/o/odnjp3bok.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dly0etbxd"/><path class="ppd-ypb8q"/><path class="odnjp3bok"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:toilet-filled" /></template>
