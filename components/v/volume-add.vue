<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/g/gztai6b3u.css';
import '../../css/d/dnjr31b9o.css';
import '../../css/i/iqq-2zk9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="gztai6b3u"/><path class="dnjr31b9o"/><path class="iqq-2zk9u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:volume-add" /></template>
