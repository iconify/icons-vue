<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wfql7tb_s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wfql7tb_s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:crosshair-3" /></template>
