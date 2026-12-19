<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ctqxr5thg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ctqxr5thg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-equal" /></template>
