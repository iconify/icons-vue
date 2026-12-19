<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j3c5lt3ou.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j3c5lt3ou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-droplet" /></template>
