<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c1ce35ebh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c1ce35ebh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:briefcase-3" /></template>
