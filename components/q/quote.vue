<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/co4j7q9nh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="co4j7q9nh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:quote" /></template>
