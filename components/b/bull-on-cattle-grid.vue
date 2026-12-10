<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/icst7lg_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="icst7lg_v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:bull-on-cattle-grid" /></template>
