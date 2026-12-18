<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c95qabccq.css';
import '../../css/w/w9dbbcbwt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c95qabccq"/><path class="w9dbbcbwt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:search-duo-solid" /></template>
