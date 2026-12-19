<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wehtcbbpx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wehtcbbpx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-chevrons-line-horiz" /></template>
