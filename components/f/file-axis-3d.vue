<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nt8vb9bxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nt8vb9bxx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-axis-3d" /></template>
