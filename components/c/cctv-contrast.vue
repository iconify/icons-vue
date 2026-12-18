<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u6cw6slfp.css';
import '../../css/j/j57hivbxj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u6cw6slfp"/><path class="j57hivbxj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cctv-contrast" /></template>
