<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cp7qub0oa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="cp7qub0oa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:heart-slash-light" /></template>
