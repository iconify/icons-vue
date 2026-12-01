<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t139kfb7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t139kfb7z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:device-sim-1-filled" /></template>
