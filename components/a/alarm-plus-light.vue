<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sons3fi-e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="sons3fi-e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-plus-light" /></template>
