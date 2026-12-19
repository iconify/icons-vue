<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cfeanpyqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cfeanpyqj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:selection-inverse" /></template>
