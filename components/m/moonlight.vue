<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jvia_980o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jvia_980o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:moonlight" /></template>
