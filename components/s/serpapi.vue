<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mar492tku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mar492tku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:serpapi" /></template>
