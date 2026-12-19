<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rt06tnbkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rt06tnbkz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-corner-u-down-left" /></template>
