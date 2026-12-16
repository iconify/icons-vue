<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xlrkn9bwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xlrkn9bwq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:list" /></template>
