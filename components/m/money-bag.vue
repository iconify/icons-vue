<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b806p9bmj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="b806p9bmj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:money-bag" /></template>
