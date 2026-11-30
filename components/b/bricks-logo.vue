<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qplfx6b0r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qplfx6b0r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bricks-logo" /></template>
