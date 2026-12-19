<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s0v3w5w4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s0v3w5w4m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pushpin-diagonal" /></template>
