<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m663c_bcp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m663c_bcp wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:signal-zero" /></template>
