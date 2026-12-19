<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kb4qqmb7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kb4qqmb7d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:whiteboard-line-down" /></template>
