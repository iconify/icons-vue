<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zo-7q1bnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zo-7q1bnd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gear-3" /></template>
