<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o1zcxry3e.css';
import '../../css/y/yu1df4bku.css';
import '../../css/j/j-htu1e7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o1zcxry3e"/><path class="yu1df4bku"/><path class="j-htu1e7b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:map-pin-pen" /></template>
