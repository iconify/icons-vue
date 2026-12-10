<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r_b7v4svk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="r_b7v4svk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:line-weight-fill" /></template>
