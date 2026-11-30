<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xeib8bm4l.css';
import '../../css/y/yu1df4bku.css';
import '../../css/j/jftc9fpkx.css';
import '../../css/x/xemszkb7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xeib8bm4l"/><path class="yu1df4bku"/><path class="jftc9fpkx"/><path class="xemszkb7g"/><path class="yu1df4bku"/><path class="jftc9fpkx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-round-pen-duotone" /></template>
