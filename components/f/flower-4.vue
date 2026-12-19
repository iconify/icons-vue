<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xx86vsbvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xx86vsbvh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flower-4" /></template>
