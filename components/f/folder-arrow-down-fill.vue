<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ii7po2j7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ii7po2j7u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-arrow-down-fill" /></template>
