<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/do-7s5bwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="do-7s5bwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:search-solid" /></template>
