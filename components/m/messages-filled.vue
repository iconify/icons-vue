<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ybtk1mxab.css';
import '../../css/v/vm4_2sb9v.css';
import '../../css/x/xj9t5hb2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ybtk1mxab"/><path class="vm4_2sb9v"/><path class="xj9t5hb2n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:messages-filled" /></template>
