<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t_v7y5b8c.css';
import '../../css/y/y4f5cjt7t.css';
import '../../css/z/zll8bccxy.css';
import '../../css/p/p3-ghccff.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t_v7y5b8c"/><path class="y4f5cjt7t"/><path class="zll8bccxy"/><path class="p3-ghccff"/><path class="t_v7y5b8c"/><path class="y4f5cjt7t"/><path class="zll8bccxy"/><path class="p3-ghccff"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:layout-grid-duotone" /></template>
