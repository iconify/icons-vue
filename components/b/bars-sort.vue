<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h51uxgb3z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h51uxgb3z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:bars-sort" /></template>
