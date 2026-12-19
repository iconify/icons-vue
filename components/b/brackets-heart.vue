<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rxbjc26il.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rxbjc26il"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-heart" /></template>
