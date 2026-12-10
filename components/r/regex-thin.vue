<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bpg8nhuer.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="bpg8nhuer"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:regex-thin" /></template>
