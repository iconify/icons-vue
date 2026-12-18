<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s6qky21_y.css';
import '../../css/y/y4qw0vo7s.css';
import '../../css/u/ues6pirar.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s6qky21_y"/><path class="y4qw0vo7s"/><path class="ues6pirar"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:git-branch-duo-solid" /></template>
