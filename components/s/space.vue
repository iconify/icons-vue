<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tuwe-13rj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tuwe-13rj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:space" /></template>
