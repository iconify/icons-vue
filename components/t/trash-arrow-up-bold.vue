<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b_zvm4bmm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="b_zvm4bmm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trash-arrow-up-bold" /></template>
