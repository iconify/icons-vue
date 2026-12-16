<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h6qwt7bit.css';
import '../../css/a/a7bh-152p.css';
import '../../css/b/bgm-umbyn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h6qwt7bit wm-a"/><path class="a7bh-152p"/><path class="bgm-umbyn wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:drafting-compass" /></template>
