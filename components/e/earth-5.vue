<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cjx9aqn8r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cjx9aqn8r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-5" /></template>
