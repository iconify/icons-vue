<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/io2pwb7jq.css';
import '../../css/j/j1d1-mbgk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="io2pwb7jq"/><path class="j1d1-mbgk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:search-duo-stroke" /></template>
