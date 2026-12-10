<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c74q2xbba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="c74q2xbba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-x-fill" /></template>
