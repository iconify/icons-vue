<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dvi5z8buj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dvi5z8buj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:todo-task" /></template>
