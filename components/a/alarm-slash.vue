<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g9719cqxs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="g9719cqxs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-slash" /></template>
