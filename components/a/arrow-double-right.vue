<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ej6sq-b-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ej6sq-b-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-double-right" /></template>
