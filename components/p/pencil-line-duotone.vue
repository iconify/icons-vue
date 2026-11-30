<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/f-c1j0pgo.css';
import '../../css/l/lsa8nwb0b.css';
import '../../css/o/ou7yjlb1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="f-c1j0pgo"/><path class="lsa8nwb0b"/><path class="ou7yjlb1b"/><path class="f-c1j0pgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pencil-line-duotone" /></template>
