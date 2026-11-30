<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b_iz0pigm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="b_iz0pigm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:glider-pattern-in-3x3-grid" /></template>
