<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j0nu1rwvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j0nu1rwvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:snowflake" /></template>
