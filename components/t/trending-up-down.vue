<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/x/xn7eohbvc.css';
import '../../css/v/viqs91bng.css';
import '../../css/i/id8hbptmx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="wm-k xn7eohbvc"/><path class="viqs91bng wm-a"/><path class="id8hbptmx wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:trending-up-down" /></template>
