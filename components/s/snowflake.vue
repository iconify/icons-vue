<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/y/y181wmbkk.css';
import '../../css/t/txw5gj7rq.css';
import '../../css/w/wahk2sbpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="wm-shadow y181wmbkk"/><path class="txw5gj7rq wm-shadow"/><path class="wahk2sbpp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:snowflake" /></template>
