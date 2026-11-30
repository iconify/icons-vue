<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jw8ihgj7g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jw8ihgj7g primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:type-on-path-duotone" /></template>
