<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uhi874qot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uhi874qot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:blender-logo" /></template>
