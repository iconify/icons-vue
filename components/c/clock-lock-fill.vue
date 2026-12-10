<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/trpuzfb5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="trpuzfb5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-lock-fill" /></template>
