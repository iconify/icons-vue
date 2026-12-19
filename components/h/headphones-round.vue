<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z65yiob5r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z65yiob5r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:headphones-round" /></template>
