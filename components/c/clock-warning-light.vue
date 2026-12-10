<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ygcmw7b4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ygcmw7b4x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-warning-light" /></template>
