<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wf4m3ccns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wf4m3ccns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hackerearth-logo-filled" /></template>
