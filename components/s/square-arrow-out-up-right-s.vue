<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g52r--bfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g52r--bfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-arrow-out-up-right-s" /></template>
