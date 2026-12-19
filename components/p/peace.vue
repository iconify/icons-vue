<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f169y7rxi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f169y7rxi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:peace" /></template>
