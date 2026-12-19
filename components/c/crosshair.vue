<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e07lf09wq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e07lf09wq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:crosshair" /></template>
