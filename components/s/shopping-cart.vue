<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0v4m0teo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0v4m0teo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shopping-cart" /></template>
