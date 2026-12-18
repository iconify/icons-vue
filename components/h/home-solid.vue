<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wn38bs0lb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wn38bs0lb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-solid" /></template>
