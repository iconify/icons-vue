<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bz49aem_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="bz49aem_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:life-ring" /></template>
