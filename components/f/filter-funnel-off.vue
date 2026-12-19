<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/px18sdbdx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="px18sdbdx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:filter-funnel-off" /></template>
