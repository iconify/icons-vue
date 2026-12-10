<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7w7c4blf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="f7w7c4blf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-pause-fill" /></template>
