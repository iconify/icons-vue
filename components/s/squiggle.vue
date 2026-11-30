<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k5x7hd7sp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k5x7hd7sp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:squiggle" /></template>
