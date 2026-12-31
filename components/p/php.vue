<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k98hn4bha.css';
import '../../css/n/n7oxxi4jo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="k98hn4bha"/><path class="n7oxxi4jo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:php" /></template>
