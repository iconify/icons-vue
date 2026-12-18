<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fdz5i1b5p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fdz5i1b5p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-left-solid" /></template>
