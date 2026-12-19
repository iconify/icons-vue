<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f2khvvqlg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f2khvvqlg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:list-arrow-up" /></template>
