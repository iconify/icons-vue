<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p36s85bhz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p36s85bhz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-element-vert-bl" /></template>
