<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmq8mq9bl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="mmq8mq9bl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-x" /></template>
