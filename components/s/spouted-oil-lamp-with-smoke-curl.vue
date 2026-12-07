<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bptpbdbdd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="bptpbdbdd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:spouted-oil-lamp-with-smoke-curl" /></template>
