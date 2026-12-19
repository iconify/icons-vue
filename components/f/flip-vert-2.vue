<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ama8f69ep.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ama8f69ep"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flip-vert-2" /></template>
