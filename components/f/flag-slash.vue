<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a3-3ufbte.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="a3-3ufbte"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:flag-slash" /></template>
