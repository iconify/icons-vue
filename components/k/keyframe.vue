<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r8j1gn9qv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r8j1gn9qv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:keyframe" /></template>
