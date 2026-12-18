<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/up9cn2bxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="up9cn2bxp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:git-branch-solid" /></template>
