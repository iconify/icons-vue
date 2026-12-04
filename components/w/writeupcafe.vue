<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cvrwhh9zj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cvrwhh9zj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:writeupcafe" /></template>
