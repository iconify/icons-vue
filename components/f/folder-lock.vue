<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/o/o7hk32bnm.css';
import '../../css/o/ovbggjswg.css';
import '../../css/y/yib4fjjjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="o7hk32bnm"/><path class="ovbggjswg"/><path class="yib4fjjjh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:folder-lock" /></template>
