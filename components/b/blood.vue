<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ix1374rts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="ix1374rts"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-icon-theme:blood" /></template>
