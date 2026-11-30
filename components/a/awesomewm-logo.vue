<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uofd3lmik.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uofd3lmik"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:awesomewm-logo" /></template>
