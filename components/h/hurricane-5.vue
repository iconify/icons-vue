<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w949j1bya.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w949j1bya"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hurricane-5" /></template>
