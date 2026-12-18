<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yuk2acc3v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yuk2acc3v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fullscreen-exit" /></template>
