<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e-5b4rbku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="e-5b4rbku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:section-sign-thin" /></template>
