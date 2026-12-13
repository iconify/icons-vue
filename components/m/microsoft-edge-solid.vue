<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l0o0pn9oy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l0o0pn9oy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:microsoft-edge-solid" /></template>
