<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fssc-pk8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fssc-pk8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:folder-solid" /></template>
