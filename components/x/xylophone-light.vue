<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cbn-bnbmn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="cbn-bnbmn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:xylophone-light" /></template>
