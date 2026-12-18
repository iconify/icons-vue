<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/czl5i4ojo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="czl5i4ojo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:circle" /></template>
