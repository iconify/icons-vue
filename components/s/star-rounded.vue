<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jhl0bdbvj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jhl0bdbvj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:star-rounded" /></template>
