<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xqqe0uigf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xqqe0uigf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-u-right-down" /></template>
