<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yal5zl1ye.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yal5zl1ye"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:dumbbell" /></template>
