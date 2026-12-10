<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f8xk5fbav.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="f8xk5fbav"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:flag-slash-fill" /></template>
