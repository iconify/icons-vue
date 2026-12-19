<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wlbfpibxl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wlbfpibxl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sidebar-left-open" /></template>
