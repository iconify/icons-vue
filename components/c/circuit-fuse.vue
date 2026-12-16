<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yduk1c4ai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yduk1c4ai"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-fuse" /></template>
