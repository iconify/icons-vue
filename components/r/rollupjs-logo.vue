<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/txn67_tai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="txn67_tai"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rollupjs-logo" /></template>
