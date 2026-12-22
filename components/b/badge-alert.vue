<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/w/wbni4d_bb.css';
import '../../css/a/aykwz1buo.css';
import '../../css/f/f6p7rebpw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="wbni4d_bb"/><path class="aykwz1buo"/><path class="f6p7rebpw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:badge-alert" /></template>
