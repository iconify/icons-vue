<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l-ly4bcvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="l-ly4bcvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:database-check-light" /></template>
