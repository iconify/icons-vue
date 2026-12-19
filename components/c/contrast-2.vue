<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jevs0zbls.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jevs0zbls"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:contrast-2" /></template>
