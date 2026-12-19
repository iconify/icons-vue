<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/js07gjbcu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="js07gjbcu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-cube" /></template>
