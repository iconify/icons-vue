<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/h2lqqcctq.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/a/a5tgygblr.css';
import '../../css/x/x3sflacnk.css';
import '../../css/a/a3r83ly1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="h2lqqcctq"/><path class="sxs-rfblv"/><path class="a5tgygblr"/><path class="x3sflacnk"/><path class="a3r83ly1q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lightbulb-off" /></template>
