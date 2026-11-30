<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dhuhe7b6i.css';
import '../../css/k/k5xtufzbh.css';
import '../../css/j/jbz8vdrnc.css';
import '../../css/d/dch6bk3kv.css';
import '../../css/d/d8-u97snb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dhuhe7b6i"/><path class="k5xtufzbh"/><path class="jbz8vdrnc"/><path class="dch6bk3kv"/><path class="d8-u97snb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:handshake" /></template>
