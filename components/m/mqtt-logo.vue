<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xczco1bpy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xczco1bpy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mqtt-logo" /></template>
