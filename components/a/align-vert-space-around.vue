<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/co4q2txgx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="co4q2txgx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:align-vert-space-around" /></template>
