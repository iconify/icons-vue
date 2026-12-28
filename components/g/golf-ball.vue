<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kd6cc9ejs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kd6cc9ejs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:golf-ball" /></template>
