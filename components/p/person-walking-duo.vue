<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rqxhcbbmz.css';
import '../../css/e/eksvmw3lk.css';
import '../../css/r/r0t85no9f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rqxhcbbmz"/><path class="eksvmw3lk wm-a"/><path class="r0t85no9f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:person-walking-duo" /></template>
