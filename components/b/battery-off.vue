<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/j/jv6462b2v.css';
import '../../css/y/yt6ozshjs.css';
import '../../css/x/xj9rr9lvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="jv6462b2v"/><path class="yt6ozshjs"/><path class="xj9rr9lvk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:battery-off" /></template>
