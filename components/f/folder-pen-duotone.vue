<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jb0j14bqb.css';
import '../../css/d/dooqx60fq.css';
import '../../css/y/ybgntz_nh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jb0j14bqb"/><path class="dooqx60fq"/><path class="ybgntz_nh"/><path class="dooqx60fq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-pen-duotone" /></template>
