<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awofk4bkm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="awofk4bkm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:drumsticks-thin" /></template>
