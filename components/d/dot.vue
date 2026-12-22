<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vx3tqhbym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vx3tqhbym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:dot" /></template>
